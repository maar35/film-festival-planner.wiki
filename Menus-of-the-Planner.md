# Menus that access Festival Planner features
The user can discover features of the Planner by looking into the menus.

The following menus are specific for the planner:
- [Film Menu](https://github.com/maar35/film-festival-planner/wiki#film)
- Screening Menu
- [Program Menu](https://github.com/maar35/film-festival-planner/wiki/Menus-of-the-Planner#program-menu)
- Navigate Menu

## Film Menu
Using the `Film` menu the user starts up the [Film Rating Dialog](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities).
The rest of the menu items offer access to all of the dialog's features.

If a [Combination Program](https://github.com/maar35/film-festival-planner/wiki/Film-Info#combination-programs) is selected, or a film that is [screened in a combination program](https://github.com/maar35/film-festival-planner/wiki/Film-Info#screened-films), the menu also allows you to navigate between [Combination Program](https://github.com/maar35/film-festival-planner/wiki/Film-Info#combination-programs) and [Screened Films](https://github.com/maar35/film-festival-planner/wiki/Film-Info#screened-films).

## Program Menu
The Program menu has the following menu items.


### Planner
Fires up the [Automatic Planner](https://github.com/maar35/film-festival-planner/wiki/Automatic-Planner)

### Analyzer
Displays an outline view intended to help understand why high rated films were not planned.

Supports three levels of outlining:
1. Unplanned films with rating 8 or higher
1. Screenings of those films
1. Attended screenings that block the outlined screening from being planned

The third level can be absent, e.g. when `Me` is not available for the outlined screening of the unplanned film.

### Fan Availability
Presents a dialog in which the availability per day of the festival can be administrated