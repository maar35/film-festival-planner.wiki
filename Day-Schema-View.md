# Responsibilities of there Day Schema View
The Day Schema displays a time scale horizontally and a list of screens vertically, creating a canvas to visualize screenings by screen, starttime and duration.

Below is the Django version, find the C# version [here](https://github.com/maar35/film-festival-planner/wiki/Main-View).

## Day Schema
The daily screenings schema view supports:
- Visualized screenings.
- Visualized fan availability.
- Navigation to other festival days.

## Screening display
Each screening in the schema features:
- It's [attendance color](https://github.com/maar35/film-festival-planner/wiki/Attendance-Status#attendance-status).
- Compact fan attendances.
- Compact fan ratings.
- A warning symbol (!) if [XYZ]().
- A link to its detail view.
- An info link that makes it the selected screening and displays a summary above the schema.
- Hovering over the selected screening summary pops up a [screening details subview](https://github.com/maar35/film-festival-planner/wiki/Day-Schema-View#screening-display).

## Screening details subview
The Screening Details Subview is a compact version of the [Screening Details View](https://github.com/maar35/film-festival-planner/wiki/Screening-Details-View#responsibilities-of-the-screening-details-view)
It contains screening details, details of the screened film, and several links:
- Screening status, verbal plus [color]((https://github.com/maar35/film-festival-planner/wiki/Attendance-Status#attendance-status)).
- Attending fans.
- Fan ratings.
- Link to the screened film details.
- Film duratioon.
- Screening duration.
- Q&A indication.
- Film subsection.
- Film description.
- Details of all [screenings of the screened film](https://github.com/maar35/film-festival-planner/wiki/Screening-Details-View#film-screenings).

