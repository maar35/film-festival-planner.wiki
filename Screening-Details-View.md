# Responsibilities of the Screening Details View
The Screening Details View should display low level details like screened film, screen, start time and duration, but also allow for managing attendances and tickets, and also displaying all screenings of the screened film.

## Low level details
These details are provided if found by the parser and exist:
- Film
- Screen
- Start date and time
- [Film details](https://github.com/maar35/film-festival-planner/wiki/Film-Details-View#film-details-view)
- Film website
- Film description
- Screening duration
- Subtitle languages
- Has Q&A
- Combination program
- Screening ID

## Manage attendance statuses
The fans who attend the current festival can be marked as:
- Attending the screening
- Holding a ticket for the screening
- Holding a confirmed ticket

## Film screenings
All screenings of the screened film are displayed.
For each screening the details below are given.
- Link to the screening in the Day Schema
- Link to the Screening Details view
- [Screening status](https://github.com/maar35/film-festival-planner/wiki/Attendance-Status#attendance-status)
- Attendants
- Fans with a ticket
- Fans with a confirmed ticket
- Available fans
- Has Q&A

For attending fans who do not have a ticket, a warning is given ($\color{rgb(255, 127, 0)}{\textsf{Janis needs a ticket}}$), just as for fans who have a ticket but do not attend ($\color{rgb(255, 127, 0)}{\textsf{John should sell}}$).

In these cases, the screening is displayed with a warning symbol in the [Day Schema](https://github.com/maar35/film-festival-planner/wiki/Day-Schema-View#responsibilities-of-there-day-schema-view).
