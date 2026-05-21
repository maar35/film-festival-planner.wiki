# Responsibilities of there Day Schema View
The Day Schema displays a time scale horizontally and a list of screens vertically, creating a canvas to visualize screenings by screen, starttime and duration.

Below is the Django version, find the C# version [here](https://github.com/maar35/film-festival-planner/wiki/Main-View).

## Day Schema
The daily screenings schema view supports:
- Visualized screenings.
- Visualized fan availability.
- Floating panel to navigate to other festival days.
- Floating warning panel with link to the [Warnings view](https://github.com/maar35/film-festival-planner/wiki/Alerts#warnings-view).
- Drop-down revealing details of the selected screening (if any).
- Filtering screens, based on the [priority](https://github.com/maar35/film-festival-planner/wiki/Theaters-View#priorities) of their theaters.

## Screening appearance
Each screening in the schema features:
- The [attendance color](https://github.com/maar35/film-festival-planner/wiki/Attendance-Status#attendance-status).
- [Compact fan attendances and ratings](https://github.com/maar35/film-festival-planner/wiki/Day-Schema-View/#fans-attendances-and-ratings-string).
  Turns green on hovering and clicking makes the screening the selected screening.
- One or more [warning symbols](https://github.com/maar35/film-festival-planner/wiki/Alerts#warning-categories) (⛔ for attendance clashes, $\color{rgb(255, 127, 0)}{\textsf{!}}$ if one or more tickets for this screening should be bought or sold, $\color{rgb(255, 219, 0)}{\textsf{?}}$ indicating unconfirmed tickets.
  Turns orange on hovering and clicking opens the [Warnings view](https://github.com/maar35/film-festival-planner/wiki/Alerts#warnings-view).
- A link to its detail view.

### Fans attendances and ratings string
- List of fan initials, current fan first then alphabetical.
- Initial is capitalized when attending the screening.
- If given, the fans rating of the screened film is displayed after the initial.

No initial if a fan doesn't attend the screening and hasn't rated it.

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

