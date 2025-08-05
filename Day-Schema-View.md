# Responsibilities of there Day Schema View
The Day Schema displays a time scale horizontally and a list of screens vertically, creating a canvas to visualize screenings by screen, starttime and duration.

Below is the Django version, find the C# version [here](https://github.com/maar35/film-festival-planner/wiki/Main-View).

## Day Schema
The daily screenings schema view supports:
- Visualized screenings.
- Visualized fan availability.
- Navigation to other festival days.
- Details drop-down pane (if a screening is the selected screening), displaying information on the selected screening including links to the film page, to other screenings of the same film, to details of all filmscreenins ABC [details](https://github.com/maar35/film-festival-planner/wiki/Day-Schema-View#screening-display).

## Screening appearance
Each screening in the schema features:
- The [attendance color](https://github.com/maar35/film-festival-planner/wiki/Attendance-Status#attendance-status).
- Compact fan attendances.
- Compact fan ratings.
- A warning symbol ($\color{rgb(255, 127, 0)}{\textsf{!}}$) if one or more tickets for this screening should be bought or sold.
- A symbol ($\color{rgb(255, 219, 0)}{\textsf{?}}$) indicating that one of more tickets for this screening are not confirmed.
- A link to its detail view.
- An info link that makes it the selected screening and displays the selected screening summary.

## Screening details
Hovering over the selected screening summary above the day schema pops up the Screening Details Subview, which is a compact version of the [Screening Details View](https://github.com/maar35/film-festival-planner/wiki/Screening-Details-View#responsibilities-of-the-screening-details-view).

It contains screening details, details of the screened film, and several links:
- Screening status, verbal plus [color](https://github.com/maar35/film-festival-planner/wiki/Attendance-Status#attendance-status).
- Attending fans.
- Fan ratings.
- Link to the screened film details.
- Film duration.
- Screening duration.
- Q&A indication.
- Film subsection.
- Film description.
- Details of all [screenings of the screened film](https://github.com/maar35/film-festival-planner/wiki/Screening-Details-View#film-screenings).

