The Film Festival Planner project consists of two GitHub projects: the Loader and the Planner.

## Loader
The Loader is written in Python, with, for some festivals, the help of [Bash scripts](https://github.com/maar35/film-festival-planner/wiki/Shell-scripts-around-the-Loader#shell-scripts).

### Loader Responsibility
- Read [festival websites](https://github.com/maar35/film-festival-planner/wiki/Supported-Festivals).
- Return [files](https://github.com/maar35/film-festival-planner/wiki/Data-Delivered-by-Loader) in the format understood by the Planner.
- Provide a possibility to automatically create sort titles.
- Provide [unique and unchanging identifiers](https://github.com/maar35/film-festival-planner/wiki/Unique-And-Unchanging-Identifiers).
- Provide functionality as described [here](https://github.com/maar35/film-festival-planner/wiki/Loader-Functional-Responsibility).
### Manual actions in the loader
The loader can't load all information. Find [here](https://github.com/maar35/film-festival-planner/wiki/Manual-Actions-on-Loader-Files) what needs to be done manually.

## Planner
The Planner was entirely written in C#, but is being [migrated to Django](https://github.com/maar35/film-festival-planner/wiki/Django-Festival-Planner-Web-Project#migration).

### Planner Responsibility
- Visually display the screenings in a [day schema](https://github.com/maar35/film-festival-planner/wiki/Day-Schema-View#responsibilities-of-there-day-schema-view).
- Provide [film details](https://github.com/maar35/film-festival-planner/wiki/Film-Details-View#film-details-view) (deprecated C# version [here](https://github.com/maar35/film-festival-planner/wiki/Film-Info-Dialog-Responsibilities)).
- Allow all registered film fans to [rate the films](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities).
- Allow to [administrate filmfan availability](https://github.com/maar35/film-festival-planner/wiki/Menus-of-the-Planner#fan-availability).
- Maintain [theaters](https://github.com/maar35/film-festival-planner/wiki/Theaters-View#theaters-view).
- Provide [screening details](https://github.com/maar35/film-festival-planner/wiki/Screening-Details-View#responsibilities-of-the-screening-details-view).
- Manage [screening attendance statuses](https://github.com/maar35/film-festival-planner/wiki/Screening-Details-View#manage-attendance-statuses) of fans.
- [Automatically plan screenings](https://github.com/maar35/film-festival-planner/wiki/Automatic-Planner) based on the ratings given by the film fans.
- Let the user [Analyze](https://github.com/maar35/film-festival-planner/wiki/Menus-of-the-Planner#analyzer) why eligible films were not automatically planned.
- [Alert](https://github.com/maar35/film-festival-planner/wiki/Alerts) the user on problems.
- Protect the user from quitting the app with [unsaved changes](https://github.com/maar35/film-festival-planner/wiki/Unsaved-changes).
- Allow the user to discover functionality by browsing [the menus](https://github.com/maar35/film-festival-planner/wiki/Menus-of-the-Planner).

## Common
Find the responsibilities that cover all related projects [here](https://github.com/maar35/film-festival-planner/wiki/Common-Responsibilities).