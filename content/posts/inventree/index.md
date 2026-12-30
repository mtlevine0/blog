---
title: "Running a Tiny Hardware Business on InvenTree"
cover:
    image: "dashboard-cover.png"
    relative: true
    alt: "Four dark dashboard panels: a table of how many of each product can be built, a stacked bar chart of units sold per day, a US map shaded by orders, and a table of units waiting to ship."
    caption: "Four of the ten widgets. Quantities and dollar amounts are masked throughout this post, and the sales and shipping data is made up."
date: 2026-12-15
draft: false
tags: ["inventree", "inventory", "self-hosted", "home-lab", "python", "django", "javascript", "claude", "product-design"]
description: "Using InvenTree to track component stock, purchase orders, builds and sales, and writing a dashboard plugin that tells me what I can build, what to reorder and whether I'm making money."
---

[InvenTree](https://inventree.org) is an open-source inventory system built for people who make things out of parts. I set it up in November to keep track of the components in my workshop. Then I started selling two of my projects, and it became the system behind the whole operation: what I have, what's on the way, what I've built and who it shipped to.

It covers most of that out of the box. What it didn't have was a single page that answered the questions I ask every day, so I wrote a plugin that adds one.

# One record from reel to buyer
My instance holds hundreds of parts, and its storage locations match real shelves, drawers and boxes. Four kinds of records do most of the work:

- **Stock.** Every item has a quantity, a location and the price I paid for it.
- **Purchase orders.** One per supplier order. Receiving it adds the stock and carries the price along.
- **Build orders.** One per batch I assemble. Completing it consumes the parts on the bill of materials (BOM) and produces finished units.
- **Sales orders.** One per customer order, whether it came from eBay, Etsy or my own site. Shipping it takes the finished unit out of stock.

```mermaid
flowchart LR
    po["Purchase order"] -- "receive" --> parts["Component stock"]
    parts -- "allocate" --> b1["Build order<br/><small>circuit board</small>"]
    b1 --> pcba["Serialized board"]
    pcba -- "allocate" --> b2["Build order<br/><small>finished product</small>"]
    parts --> b2
    b2 --> unit["Finished unit"]
    unit -- "ship" --> so["Sales order"]
```

The links between them are what I like most. Merrymaker, the product version of my [Open Jingle Bells]({{< ref "posts/open-jingle-bells/part-1-ojb-module" >}}) module, is a finished unit that contains a circuit board, which contains an ESP32. The unit and the board share a serial number, and the ESP32's serial is its MAC address. If a unit comes back, I can follow it to its board, to the ESP32 on that board, and to the purchase order the ESP32 arrived on.

![Render of the Merrymaker circuit board, a green PCB with an ESP32 module, three buttons and a USB-C connector](merrymaker-board.jpg "The Merrymaker rev 3 board. In InvenTree it's a serialized part with its own BOM, and the ESP32 is installed inside it.")
{.half}

Revisions work the same way. Merrymaker rev 2 and rev 3 are separate parts with separate BOMs, and InvenTree knows one is a revision of the other.

![InvenTree's Installed Items tab for a Merrymaker board, listing one ESP32-S3 module. The serial numbers are masked](installed-items.png "A Merrymaker board in InvenTree, with the ESP32 installed in it. Clicking through leads to the purchase order it came from. Serials are masked.")

# The dashboard
InvenTree's dashboard is made of widgets, and plugins can add their own. Mine adds ten. They fall into two groups: running the workshop and understanding the money.

## What to build, buy and ship

| Widget | The question it answers |
|---|---|
| Pending shipment | What do I still owe people, and do I have the stock to cover it? |
| Can I build? | How many of each product could I make right now? After open orders arrive? |
| Reorder list | Which parts do I need to order to reach my target quantity? |
| Incoming orders | What's in transit, how old is it, and does a build depend on it? |
| Put-away | What arrived that I haven't shelved yet? |

![The pending shipment widget, listing units to ship, allocated units, free stock and a status for each product](pending-shipment.png "Pending shipment, with sample orders. Red means I've promised more than I have.")

"Can I build?" is the one I'd miss most. It names the part that's holding each product back, which is usually something boring like a power supply.

![The Can I build widget, showing the buildable quantity and the limiting parts for five products](can-i-build.png "Can I build?, with the quantities masked. Power supplies limit Merrymaker, and pogo pins limit TrackTap.")

The calculation is recursive. To count how many Merrymakers I can make, it needs to know how many boards I have plus how many more I could make from loose components. Simplified, it looks like this:

```python
def available(part):
    """Units I have, plus units I could make."""
    qty = stock(part)
    if part.assembly:
        qty += buildable(part)
    return qty

def buildable(assembly):
    """The scarcest BOM line sets the limit."""
    return min(
        sum(available(p) for p in line_parts(line)) // line.quantity
        for line in bom_lines(assembly)
    )
```

`line_parts` returns the part on the BOM line and any approved substitutes. The real version can also count parts that are on order, which is where the "after incoming" column comes from.

The reorder list runs the same idea in reverse. I set a target in the plugin's settings, and it expands the BOM into individual components, subtracts what's in stock and on order, and lists the rest. Each row shows who I bought the part from last time.

![The reorder list widget, with needed, stocked, on-order and to-order quantities for each part](reorder-list.png "What I'd need to order for the next batch of IN-9 spectrum analyzers. I masked the quantities and removed the price column.")

## Where the money goes

| Widget | The question it answers |
|---|---|
| Sales & profit | After parts, fees and shipping, what did I actually make? |
| Sales by day | How are sales moving, split by product or platform? |
| Sales by state | Where are orders shipping to? |
| Unit cost & margin | What does each revision cost, and which parts drive that? |
| Inventory value & spend | How much money is sitting on my shelves? |

Revenue is easy to look up, and every marketplace will show it to you. Profit is harder because the pieces live in different places. The marketplace knows its fees, the shipping label has its own price, and only my inventory system knows what the parts cost.

InvenTree lets a sales order carry extra lines that aren't parts, so I record each fee and shipping label there as a negative amount. The order's total then matches what the marketplace says I earned.

The cost of parts comes from the build. When a unit ships, the widget finds the build that made it and adds up what that build consumed at the price I paid for each item. If a batch of ESP32s costs more than the last one, the units made from that batch show a lower margin. Anything without a recorded cost falls back to an estimate, and the widget marks those numbers so I don't mistake them for real ones.

![The sales and profit widget, with totals across the top and tables by product, channel and week. All dollar amounts are masked](sales-and-profit.png "Sales & profit, with sample data and the numbers masked. The asterisk marks a cost that includes an estimate.")

Sales by day and sales by state are interactive. The plugin sends the raw rows to the browser, and a small script handles the grouping and filtering. Switching from revenue to units doesn't need another trip to the server.

![The sales by day widget, a stacked bar chart of units per day with a 7-day average line](sales-by-day.png "Sales by day, with sample data.")

![The sales by state widget, a US map shaded by order count next to a ranked table of states](sales-by-state.png "Sales by state, with sample data. The state outlines ship with the plugin, so nothing loads from a CDN.")

# How the plugin works
An InvenTree plugin is a Python class. Mixing in `UserInterfaceMixin` and returning a list of widgets is enough to put something on the dashboard:

```python
class DashboardPlugin(SettingsMixin, UserInterfaceMixin, InvenTreePlugin):
    NAME = 'MyDashboard'
    SLUG = 'my-dashboard'

    def get_ui_dashboard_items(self, request, context, **kwargs):
        return [{
            'key': 'buildability',
            'title': 'Can I build?',
            'source': self.plugin_static_file('dashboard.js:renderDashboardItem'),
            'context': {'html': render_buildability()},
            'options': {'width': 12, 'height': 3},
        }]
```

Most of my widgets are HTML tables rendered in Python, and the JavaScript only drops them into the page. The plugin runs inside InvenTree's own Django process, so it can query the database models directly instead of going through the REST API.

# What went wrong
- **The dashboard timed out.** InvenTree moved from my desktop to an older, slower server in December, and the dashboard started saying "Failed to load widgets." My plugin was taking about 10 seconds to respond because it looked up the same parts over and over while walking the BOMs. Remembering each answer for the length of one request cut that to under 3 seconds with identical output.
- **Then the cache quietly stopped working.** InvenTree reloads plugin modules, so two of my files ended up holding different copies of the module that owned the cache. Nothing broke. It was just slow again, at about 7 seconds. The plugin now logs a warning with a time for each widget when a load takes more than 5 seconds.
- **Browsers kept running old JavaScript.** Even a hard refresh didn't pick up my changes. The fix was to put a hash of the contents in each script's filename.
- **The database isn't the shelf.** InvenTree said I still had pogo pins in stock. I had none, and several orders waited until more arrived. The math in these widgets is only as good as the last stock count.

![Two small black 3D-printed connectors joined by a cable, each with two gold pogo pins on its end](tracktap-pogo-pins.jpg "TrackTap uses four pogo pins per unit, two at each end.")

# Keeping it up to date
A system like this only works if every order and every part gets entered, and data entry is the first thing I'd skip on a busy day. So I handed most of it to Claude Code. InvenTree has a full REST API, and a small Python script wraps the steps I repeat: create a sales order, assign a serial number, build, ship, log a purchase.

Claude reads the order page in my browser and calls the script. The script checks the current state before it writes anything, and it stops at the first error. It also refuses to ship an order without a build or finished stock behind it, which keeps the cost numbers honest.

I still make the calls that matter. Claude quotes postage before buying it, and any order going overseas needs my explicit approval.
