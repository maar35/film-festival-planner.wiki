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
* To allow all registered film fans to rate the films
* To plan screenings bases on the ratings given by the film fans