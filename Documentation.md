The Film Festival Planner project consists of two GitHub projects: the Loader and the Planner.

## Loader
The Loader is written in Python, with, for some festivals, the help of Bash scripts.

### Loader Responsibility
* To read the festival websites
* Return in the format understood by the Planner:
  * Films list
  * Film Info XML
  * Screens list
  * Screenings list
* Provide unique and unchanging identifiers for:
  * Films
  * Screens

## Planner
The Planner is entirely written in C#.

### Planner Responsibility
* To visually display the screenings
  * Screenings are arranged in schema's per day
  * Each screening is represented by a label
    * Horizontal orientation of a screening labels indicate start- and end time
    * Vertical position of screening labels indicate the screen 
    * Label colors indicate attendance status
  * Each screening label has a click pad attached to the left of it
    * Clicking screening click pads selects the screening and triggers a Screening Info dialog
    * Click pads visually indicate
      * Film fan ratings
      * Warnings
      * Ticket status
      * Whether screening is automatically programmed
      * Availability of on-demand screenings 
* To allow all registered film fans to rate the films
* To plan screenings bases on the ratings given by the film fans