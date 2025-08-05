# Warnings
On this page the warning system in the web app is described.

The [old C# alert system](https://github.com/maar35/film-festival-planner/wiki/Alerts-in-C%23#alerts-in-c), which is being decommissioned, is documented [here](https://github.com/maar35/film-festival-planner/wiki/Alerts-in-C%23#alerts-in-c).

### Summary
Warnings in the web app are visible in:
- The screenings in the daily schema to which warnings apply
- The Warnings view
- The floating Warning Statistics mini-view

## Warning types
Below are the different warning types. They fall in three categories, indicated by symbols as displayed in the table.

- Attendance warnings, important to fix because they mostly indicate impossible situations
- Ticket buy sell warnings, the film fan needs actively fix these situations, attending a screening but having no ticket, or having a ticket but not attending
- Ticket confirmation warnings, a bit more should passive since the fan should wait till a ticket is confirmed (and then administrate it in the [Film Details](https://github.com/maar35/film-festival-planner/wiki/Screening-Details-View#manage-attendance-statuses) page)

Warning categories:
| Warning category            | Symbol                                  | Wording color                                |
|:----------------------------|:---------------------------------------:|:---------------------------------------------|
| Attendance warning          | ⛔                                      | $\color{rgb(255, 38, 0)} {\textsf{Red}}$     |
| Ticket buy sell warning     | $\color{rgb(255, 127, 0)} {\textsf{!}}$ | $\color{rgb(255, 127, 0)} {\textsf{Orange}}$ |
| Ticket confirmation warning | $\color{rgb(255, 219, 0)} {\textsf{?}}$ | $\color{rgb(255, 219, 0)} {\textsf{Yellow}}$ |

Warnings:
| Warning type              | Warning category                        | Description |
|:--------------------------|:---------------------------------------:|:--------------|
| Attends same film         | ⛔                                      | One fan attends the same film more than once |
| Attends overlapping       | ⛔                                      | A fan attends overlapping screenings |
| Attends while unavailable | ⛔                                      | A fan attends a screening while being (partly) unavailable | 
| Needs ticket              | $\color{rgb(255, 127, 0)} {\textsf{!}}$ | A fan attends a screening but has no ticket |
| Awaits confirmation       | $\color{rgb(255, 219, 0)} {\textsf{?}}$ | A fan attends a screening, has a ticket but awaits confirmation |
| Should sell ticket        | $\color{rgb(255, 127, 0)} {\textsf{!}}$ | A fan has a ticket for a screening that he (mf+) doesn't attend |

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


