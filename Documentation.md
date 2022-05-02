The Film Festival Planner project consists of two GitHub projects: the Loader and the Planner.

## Loader
The Loader is written in Python, with, for some festivals, the help of Bash scripts.

### Loader Responsibility
- Read [festival websites](https://github.com/maar35/film-festival-planner/wiki/Supported-Festivals)
- Return [files](https://github.com/maar35/film-festival-planner/wiki/Data-Delivered-by-Loader) in the format understood by the Planner
- Provide [unique and unchanging identifiers](https://github.com/maar35/film-festival-planner/wiki/Unique-And-Unchanging-Identifiers)
- Provide functionality as described [here](https://github.com/maar35/film-festival-planner/wiki/Loader-Functional-Responsibility)

### Manual actions in the loader
The loader can't load all information. Find [here](https://github.com/maar35/film-festival-planner/wiki/Manual-Actions-on-Loader-Files) what needs to be done manually.

## Planner
The Planner is entirely written in C#.

### Planner Responsibility
* To [visually display the screenings](https://github.com/maar35/film-festival-planner/wiki/Main-View)
* To allow displaying information on films
  - Film Information is displayed in the [Film Info Dialog](https://github.com/maar35/film-festival-planner/wiki/Film-Info-Dialog-Responsibilities)
* To allow all registered film fans to rate the films
  - Rating films is done in the [Film Ratings Dialog](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities) that can be triggered from the main view
  - From the Film Rating view, it is also possible to:
    - Display the full film info as stored in the app
    - Combine titles that refer to the same film (e.g. "Riders of Justice" and "Opening Night: Riders of Justice"
    - Undo combining of titles
* To [automatically plan screenings](https://github.com/maar35/film-festival-planner/wiki/Automatic-Planner) based on the ratings given by the film fans