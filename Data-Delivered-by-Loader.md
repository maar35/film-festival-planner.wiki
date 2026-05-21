# Exchange of data files
The files in the table below are in a format that is understood by the Planner (C# or Django, see [migration](https://github.com/maar35/film-festival-planner/wiki/Django-Festival-Planner-Web-Project)).

## Writing responsibility
The responsibility to write these files can be:
- Loader (in module `planner_interface.py` exclusively)
- Django app `loader` (`theater data dumper` form)

## Reading responsibility
The responsibility to read and process the data can be:
- C# planner project
- Django app `loader` (e.g. `theater data loader` form)

## Data transfer summary
| File              | Directory    | Write | Read |
|-------------------|--------------|-----------------------|----|
| Films list        | Per festival | Loader                | Django |
| Ratings list      | Per festival | `rating dumper`       | Django |
| [Film Info](https://github.com/maar35/film-festival-planner/wiki/Film-Info) XML               | Per festival | Loader | C# |
| Film Info [YML](https://github.com/maar35/film-festival-planner/wiki/Data-Delivered-by-Loader/yml-status)    | Per festival | Loader                | `film rating view`    |
| Sections list     | Per festival | Loader                | Django |
| [Subsections](https://github.com/maar35/film-festival-planner/wiki/Film-Info#subsection) list | Per festival | Loader | Django |
| Cities list       | Common       | `theater data dumper` | Django |
| [Theaters](https://github.com/maar35/film-festival-planner/wiki/Theaters-View#theaters-view) list     | Common       | `theater data dumper` | Django |
| Screens list      | Common       | `theater data dumper` | Django |
| Screenings list   | Common       | Loader                | Django |
| New cities list   | Common       | Loader                | `theater data loader` |
| New theaters list | Common       | Loader                | `theater data loader` |
| New screens list  | Common       | Loader                | `theater data loader` |


### YML status
We're moving from XML toward YML.
This has to do with the better readability of YML, but also with ease of use in Python/Django.

At this time, only the description from the [film info](https://github.com/maar35/film-festival-planner/wiki/Film-Info) is passed to Django, in `csv` format (sorry, the extension is `.yml`).

Work in progres!