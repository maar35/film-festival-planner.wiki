# Responsibilities of there Day Schema View
The Day Schema displays a time scale horizontally and a list of screens vertically, creating a canvas to visualize screenings by screen, starttime and duration.

Below is the Django version, find the C# version [here](https://github.com/maar35/film-festival-planner/wiki/Main-View).

## Day Schema
The daily screenings schema view supports:
- Visualized screenings.
- Visualized fan availability.
- Navigation to other festival days.
- Drop-down revealing details of the selected screening (if any).

## Screening appearance
Each screening in the schema features:
- The [attendance color](https://github.com/maar35/film-festival-planner/wiki/Attendance-Status#attendance-status).
- Compact fan attendances and ratings.
  Turns green on hovering and clicking makes the screening the selected screening.
- A [warning](https://github.com/maar35/film-festival-planner/wiki/Alerts#warning-categories) symbol (⛔ for attendance clashes, $\color{rgb(255, 127, 0)}{\textsf{!}}$ if one or more tickets for this screening should be bought or sold, $\color{rgb(255, 219, 0)}{\textsf{?}}$ indicating unconfirmed tickets.
  Turns orange on hovering and clicking opens the [Warnings](https://github.com/maar35/film-festival-planner/wiki/Alerts#warnings-view) view.
- A link to its detail view.

## Screening details
Hovering over the selected screening summary above the day schema pops up the Screening Details Subview, which is a compact version of the [Screening Details View](https://github.com/maar35/film-festival-planner/wiki/Screening-Details-View#responsibilities-of-the-screening-details-view).

It contains screening details, details of the screened film, and several links:
- Screening status, verbal plus [color](https://github.com/maar35/film-festival-planner/wiki/Attendance-Status#attendance-status).
- Attending fans.
- Fan ratings.
- Link to the screened [film details]() TODO.
- Film duration.
- Screening duration.
- Q&A indication.
- Film subsection.
- Film description.
- Details of all [screenings of the screened film](https://github.com/maar35/film-festival-planner/wiki/Screening-Details-View#film-screenings).

