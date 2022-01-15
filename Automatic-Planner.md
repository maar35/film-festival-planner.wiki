# Automatic Planner
## Responsibilities
- Automatically set screenings to *Attend by me*, based on the ratings given to films.
- To visually mark automatically planned screenings.
- Being able to undo the automatic planner.

## Way of working
Only films are considered which have rating equal to or higher than `FilmRating.LowestSuperRating`.

Only films are considered that are Plannable ([see below](https://github.com/maar35/film-festival-planner/wiki/Automatic-Planner#plannable-screenings)).

Plannable screenings are [sorted](https://github.com/maar35/film-festival-planner/wiki/Automatic-Planner#order-of-selecting-screenings) and then set to `Attended by me` if that's still possible.

### Plannable screenings
A screening is considered if it:
- Is screened when I am available (not considered in OnDemand films)
- Is not attended by me
- Has enough travel time to adjacent screenings that are attended by me (not considered in OnDemand films)
- Is not sold out
- Is not screened in a physical location when option `VisitPhysical` is off

### Sorting order of selecting screenings
Plannable screenings are considered in this order.
- Is attended by friend (preferred).
- Screening has status `Free`, meaning that screening doesn't overlap a screening attended by me (or hasn't enough travel time), screening is not attended by a friend, film is not attended by me in another screening. 
- Number of screenings of the film (prefer less screenings).
- Screening is OnDemand.
- StartTime (walk through screenings from the last screening on the last Festival day backward).
