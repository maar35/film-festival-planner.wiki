# Automatic Planner
## Responsibilities
- Automatically set screenings to *Attend by me*, based on the ratings given to films.
- To visually mark automatically planned screenings.
- Being able to undo the automatic planner.

## Way of working
Only films are considered which have rating equal to or higher than `FilmRating.LowestSuperRating`.
Only films are considered the are Plannable ([see below](https://github.com/maar35/film-festival-planner/wiki/Automatic-Planner#plannable-screenings)).
Plannable screenings are [sorted]() and then set to `Attended by me` if that's still possible.
### Plannable screenings
### Order of selecting screenings