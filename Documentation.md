The Film Festival Planner project consists of two GitHub projects: the Loader and the Planner.

## Loader
The Loader is written in Python, with, for some festivals, the help of Bash scripts.

### Loader Responsibility
* To read the festival websites:
  * IFFR
  * NFF
  * IDFA
  * Imagine
* Return in the format understood by the Planner:
  * Films list
  * Film Info XML
  * Screens list
  * Screenings list
* Provide unique and unchanging identifiers for:
  * Films
  * Screens
* Provide functionality as described [here](https://github.com/maar35/film-festival-planner/wiki/Loader-Functional-Responsibility)

## Planner
The Planner is entirely written in C#.

### Planner Responsibility
* To visually display the screenings
  * Screenings are arranged in schema's per day, this is the main view
  * Each screening is represented by a label
    * Horizontal orientation of a screening labels indicate start- and end time
    * Vertical position of screening labels indicate the screen 
    * Label colors indicate attendance status
  * Each screening label has a click pad attached to the left of it
    * Clicking screening click pads selects the screening and triggers a [Screening Info dialog](https://github.com/maar35/film-festival-planner/wiki/Screening-Info-dialog-responsibilities)
    * Click pads visually indicate
      * Film fan ratings
      * Warnings
      * Ticket status
      * Whether screening is automatically programmed
      * Availability of on-demand screenings
* To allow displaying information on films
  * Film Information is displayed in the [Film Info Dialog](https://github.com/maar35/film-festival-planner/wiki/Film-Info-Dialog-Responsibilities)
* To allow all registered film fans to rate the films
  * Rating films is done in the [Film Ratings Dialog](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities) that can be triggered from the main view
  * From the Film Rating view, it is also possible to:
    * Get the full film info stored in the app
    * Combine titles that refer to the same film (e.g. "Riders of Justice" and "Opening Night: Riders of Justice"
    * Undo combining of titles
* To [automatically plan screenings](https://github.com/maar35/film-festival-planner/wiki/Automatic-Planner) based on the ratings given by the film fans