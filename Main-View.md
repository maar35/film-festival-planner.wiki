# Daily Screenings View

## Daily Schema
* Screenings are arranged in schema's per day, this is the main view

## Screening label
* Each screening is represented by a label
  * Horizontal orientation of a screening labels indicates start- and end time
  * Vertical position of screening labels indicates the screen 
  * Label colors indicate attendance status
* Each screening label has a [click pad](https://github.com/maar35/film-festival-planner/wiki/Main-View/_edit#screening-click-pad) attached to the left of it
  * Clicking screening click pads selects the screening and triggers a [Screening Info dialog](https://github.com/maar35/film-festival-planner/wiki/Screening-Info-dialog-responsibilities)

## Screening click pad
Click pads are used in all views where screenings are displayed:
- Daily Schema
- [Screening Info](https://github.com/maar35/film-festival-planner/wiki/Screening-Info-dialog-responsibilities) Dialog
- [Film Info](https://github.com/maar35/film-festival-planner/wiki/Film-Info-Dialog-Responsibilities) Modal
- Analyzer

Click pads visually indicate:
* Film fan ratings
* [Warnings](https://github.com/maar35/film-festival-planner/wiki/Main-View#warning-symbol)
* Ticket status
* Whether screening is automatically programmed
* Availability of on-demand screenings

### Warning symbol
Within a click pad, a warning symbol appear in the cases below.

The warning symbol is a yellow triangle with an exclamation mark ⚠︎.

warning types:
- Multiple screenings of the same film attended
- Screenings attended that overlap in time
- Screening attended that is screened when the film fan is unavailable
