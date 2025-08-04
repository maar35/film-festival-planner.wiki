# Warnings
Below the warning system written in Django code is described.

The [old C# alert system](https://github.com/maar35/film-festival-planner/wiki/Alerts-in-C%23#alerts-in-c), which is being decommissioned, is documented [here](https://github.com/maar35/film-festival-planner/wiki/Alerts-in-C%23#alerts-in-c)

### Summary
Warnings in the web app are visible in
- The screenings in the daily schema to which warnings apply
- The Warnings view
- The floating Warning Statistics mini-view

## Screening warnings

**BLA**
When the Screening Warnings or the Ticket Problems toolbar items are clicked, the Warnings dialog appears.

The Warnings dialog displays a list of all screenings that need alerts.

A screening in the list can be clicked to navigate to it's [day schema](https://github.com/maar35/film-festival-planner/wiki/Main-View#daily-schema) and open it's [Screening Info dialog](https://github.com/maar35/film-festival-planner/wiki/Screening-Info-dialog-responsibilities).

To the right of each screening in the list is checkbox labeled 'Tickets' with the same effect as the 'Tickets bought' checkbox in the [Screening Info dialog](https://github.com/maar35/film-festival-planner/wiki/Screening-Info-dialog-responsibilities).
This allows ticket problems to be solved within the Warnings dialog.

When changing the ticket status, the user is protected against [unsaved changes](https://github.com/maar35/film-festival-planner/wiki/Unsaved-changes)

## Warnings view

**BLA**
Screening warnings concern unfortunate planned screenings.

Warning types are:
- Multiple screenings of the same film attended
- Screenings attended that overlap in time
- Screening attended that is screened when the film fan is unavailable

In all these cases, a warning symbol (a yellow triangle with an exclamation mark ⚠️) appears in the [click pad](https://github.com/maar35/film-festival-planner/wiki/Main-View#screening-click-pad) of the screening concerned.

If applicable, the warning type is displayed in the [Screening Info dialog](https://github.com/maar35/film-festival-planner/wiki/Screening-Info-dialog-responsibilities).

## Floating warning statistics mini-view

## Warning types
Below are the different warning types. They fall in three categories, indicated with symbols as displayed in the table.
| Warning type              | Warning category            | Symbol | Frame color |
|:--------------------------|:----------------------------|:------:|:------------|
| Attends same film         | Attendance warning          | ⛔ |                           |
| Attends overlapping       | Attendance warning          | ⛔ |$\color{rgb(176, 0, 176)} {\textsf{Purple}}$ |
| Attends while unavailable | Attendance warning          | ⛔ |$\color{rgb(38, 255, 176)} {\textsf{Aqua}}$  | 
| Needs ticket              | Ticket buy sell warning     | $\color{rgb(255, 127, 0)} {\textsf{!}}$ |                          |
| Awaits confirmation       | Ticket confirmation warning | ? | |
| Should sell ticket        | Ticket buy sell warning     | ! | |

Attendance warning symbol
Ticket buy sell warning symbol
Ticket confirmation warning symbol


**BLA**
Ticket problems concern the need for, or superfluousness of, tickets for screenings.

The ticket status values are:
| Ticket Status | `Me` attends | Tickets bought | Frame color |
|:--------------|:------------:|:--------------:|:------------|
| `NoTicketsNeeded` | 𐄂 | 𐄂 |                           |
| `MustBuyTickets`  | ✓ | 𐄂 |$\color{rgb(176, 0, 176)} {\textsf{Purple}}$ |
| `MustSellTickets` | 𐄂 | ✓ |$\color{rgb(38, 255, 176)} {\textsf{Aqua}}$  | 
| `TicketsArranged` | ✓ | ✓ |                           |

Of these, `MustBuyTickets` and `MustSellTickets` are considered problems.

In case of ticket problems, the screening's [click pad](https://github.com/maar35/film-festival-planner/wiki/Main-View#screening-click-pad) gets a colored frame, Purper for `MustBuyTickets`, Aqua for `MustSellTickets`. The [screening label](https://github.com/maar35/film-festival-planner/wiki/Main-View#screening-label) background will be colored Purple or Aqua likewise.


