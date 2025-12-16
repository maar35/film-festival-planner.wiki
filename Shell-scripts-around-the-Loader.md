### Warning
This is rather technical than functional documentation.
We reached the point that this is allowed by the Team.
Each piece of technical documentation will have the following mark on top:

### _Technical_

# Shell scripts
Mainly for use in the Loader, some shell scripts are developed, all written in `bash`.
These scripts reside in the Tools directory (`~/Projects/FilmFestivalPlanner/Tools/`).

## Usage
These scripts are used to
- Backup data
- Move data to the ["interface" directory](https://github.com/maar35/film-festival-planner/wiki/Shell-scripts-around-the-Loader#interface-directory)
- Compare data between the["planner data" directory](https://github.com/maar35/film-festival-planner/wiki/Shell-scripts-around-the-Loader#_planner_data-directory) and the "interface" directory
- Source commonly used functions in `bash` scripts

Also, one-off scripts (like converting a `_bak`, `_bak/_bak`, `_bak/_bak/_bak`, ... hierarchy into archive files in one specific directory) are developed here.

### `Interface` directory
In the C# period, data files (`.csv` and `.txt`) were written in the [planner data directory](https://github.com/maar35/film-festival-planner/wiki/Shell-scripts-around-the-Loader#_planner_data-directory) by the parser and moved to the [interface directory](https://github.com/maar35/film-festival-planner/wiki/Shell-scripts-around-the-Loader#festivalplan-directory) (`FestivalPlan`) to be used as input for the C# application.

## Loader directories
Directories used by the Loader reside in directories that are dedicated to film festival editions.

The root of these festival edition directories is `~/Documents/Film/`. Below this root directory is a tree of directories named `<festival base name>/<festival base name><festival year)/` eg. `IFFR/IFFR2026/`.

Below each festival edition directory the following subdirectories are created by the Loader (in `parse_tools.py`):
- `_website_data`
- `_planner_data`
- `FestivalPlan`

The next paragraphs give an overview of the function of these directories.

### `_website_data` directory
The parser starts with finding relevant web pages and copies the HTML code in files (eg. `film_page_042.html` or `subsection_004_02.html`) in `_website_data` as to develop the parse code without reading websites with every try.

### `_planner_data` directory
Based on the website data it reads, the parser writes files in the `_planner_data`.
There are files that represent entities in the app (eg. `films.csv` and `screenings.csv`), a `debug.txt` file and a file that guarantees [unchanging identifiers](https://github.com/maar35/film-festival-planner/wiki/Unique-And-Unchanging-Identifiers#responsibility-to-provide-unique-identifiers) for films.
Also a config file `local_config.yml` is placed here for festival edition specific constants.

### `FestivalPlan` directory
In the C# days, the application read its input data from the "interface" directory (`FestivalPlan`).

In the Django period, this directory is used to copy data from the [planner data directory](https://github.com/maar35/film-festival-planner/wiki/Shell-scripts-around-the-Loader#_planner_data-directory) to, when it can be loaded correctly in the Django app.
