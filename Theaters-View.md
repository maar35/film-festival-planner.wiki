# Theaters View
The Theaters view lists all theaters that participate in supported festivals.

## Theater properties
Theaters have these properties:
- City
- Parse name
- Abbreviation
- [Priority](https://github.com/maar35/film-festival-planner/wiki/Theaters-View#priorities)

## Responsibilities of the Theater View
Responsibilities are as listed below.
- Group theaters by city
- Place theaters in the current festival city on top of the list
- Display the current festival city names in the festival color
- Display the Theater Parse Name of each theater
- Display the Theater Abbreviations in the priority color of their theater
- Provide a link for each theater to its [Theater Details view](https://github.com/maar35/film-festival-planner/wiki/Theaters-View#theater-details-view)
- Allow the user to set a [priority](https://github.com/maar35/film-festival-planner/wiki/Theaters-View#priorities)
- Display the number of scenes of each theater

### Theater Details view
The Theater Details view displays some details and lets the user maintain the theater abbreviation and its screens

#### Details
- Parse name as found on the festival website.
  In the [Festival Loader](https://github.com/maar35/film-festival-planner/wiki/Documentation#loader) it is possible to "correct" theater names if they are inconsequent per festival period.
- [Priority](https://github.com/maar35/film-festival-planner/wiki/Theaters-View#priorities) for use in the [Automatic Planner](https://github.com/maar35/film-festival-planner/wiki/Automatic-Planner#automatic-planner)
- ID in the database
- ID in the Loader
- City
- Country
- Theater abbreviation, maintainable by the user

#### Screens
for each screen of the theater, the following is listed.
- Screen parse name
- ID in the database
- ID in the Loader
- Base abbreviation of the screen, maintainable bay the user
- Abbreviation as used in the [Day Schema](https://github.com/maar35/film-festival-planner/wiki/Day-Schema-View), which is a combination of theater- and screen abbreviation.

### Priorities
For use in the [Automatic Planner](https://github.com/maar35/film-festival-planner/wiki/Automatic-Planner#automatic-planner), each theater has a priority.

Each priority has a specific color, that is used in the [Day Schema](https://github.com/maar35/film-festival-planner/wiki/Day-Schema-View) to mark the screens.

These are the priorities, each with its color:
- High ($\color{rgb(255,127,80)}{\textsf{Coral}}$)
- Low ($\color{rgb(176,224,230)}{\textsf{PowderBlue}}$)
- No Go ($\color{rgb(112,128,144)}{\textsf{SlateGray}}$)



