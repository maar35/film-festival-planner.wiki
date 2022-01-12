# Daily Screenings View
  * Screenings are arranged in schema's per day, this is the main view
  * Each screening is represented by a label
    * Horizontal orientation of a screening labels indicates start- and end time
    * Vertical position of screening labels indicates the screen 
    * Label colors indicate attendance status
  * Each screening label has a _click pad_ attached to the left of it
    * Clicking screening click pads selects the screening and triggers a [Screening Info dialog](https://github.com/maar35/film-festival-planner/wiki/Screening-Info-dialog-responsibilities)
    * Click pads visually indicate:
      * Film fan ratings
      * Warnings
      * Ticket status
      * Whether screening is automatically programmed
      * Availability of on-demand screenings
