# Daily Screenings View

## Transition
The Daily Screening View is being replaced by te Day Schema view in Django.

See below and [the migration page](https://github.com/maar35/film-festival-planner/wiki/Django-Festival-Planner-Web-Project#django-festival-planner-project) for more details

## Daily Schema
Screenings are arranged in schema's per day, this is the main view.

This is realized in [Django]() too.

## Screening label
- Each screening is represented by a label
  - Horizontal orientation of a screening labels indicates start- and end time
  - Vertical position of screening labels indicates the screen 
  - Label colors indicate [attendance status](https://github.com/maar35/film-festival-planner/wiki/Attendance-Status)
- Each screening label has a [click pad](https://github.com/maar35/film-festival-planner/wiki/Main-View#screening-click-pad) attached to the left of it
  - Clicking screening click pads selects the screening and triggers a [Screening Info dialog](https://github.com/maar35/film-festival-planner/wiki/Screening-Info-dialog-responsibilities)

## Screening click pad
Click pads are used in all views where screenings are displayed:
- [Daily Schema](https://github.com/maar35/film-festival-planner/wiki/Main-View#daily-schema)
- [Screening Info](https://github.com/maar35/film-festival-planner/wiki/Screening-Info-dialog-responsibilities) Dialog
- [Film Info](https://github.com/maar35/film-festival-planner/wiki/Film-Info-Dialog-Responsibilities) Modal
- [Warnings Dialog](https://github.com/maar35/film-festival-planner/wiki/Alerts#warnings-dialog)
- [Analyzer](https://github.com/maar35/film-festival-planner/wiki/Menus-of-the-Planner#analyzer)

Click pads visually indicate:
- Film fan ratings
- [Screening warnings](https://github.com/maar35/film-festival-planner/wiki/Alerts#warnings-dialog)
- [Ticket status](https://github.com/maar35/film-festival-planner/wiki/Alerts#ticket-problems)
- Screening status (available or sold out)
- Whether screening is automatically programmed
- Availability of on-demand screenings
