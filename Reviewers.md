# Reviewers Page
The Reviewers page lists reviewers of films from all festivals (at the moment that's IFFR 2024 only).

## Layout
Per reviewer (listed vertically) the following statistics are displayed.
- `#Films` reviewed by this reviewer.
- `#Judged`, number of reviewed films that were judged by one or more film fans.
- `Discrepancy avg`, average [judgement discrepancy](https://github.com/maar35/film-festival-planner/wiki/Reviewers#discrepancy) for all fans.
- Per film fan:
  - `Fan #judged`.
  - `Fan discrepancy avg`.
  - `Fan discrepancy min/max`.

## View states
The reviewers page (or view) has two states, toggle through link in the `#Judged` column.
- Hiding reviewers who have no films [judged](https://github.com/maar35/film-festival-planner/wiki/Django-Festival-Planner-Web-Project/#judgement) by our film fans, sorted by average difference between [ratings](https://github.com/maar35/film-festival-planner/wiki/Django-Festival-Planner-Web-Project/#judgement) and [votes](https://github.com/maar35/film-festival-planner/wiki/Django-Festival-Planner-Web-Project/#votes).
- Displaying all reviewers, sorted by reviewer.

## Details dropdown
Furthermore, hovering over the name of a reviewer who has reviewed films that were judged by film fan causes a details dropdown.

The details dropdown displays rating, vote and discrepancy per film fan per reviewed film.

### Discrepancy
The difference between pre-attendance rating and post-attendance vote is called **discrepancy** in the app.

A negative discrepancy means that a film was judged higher after attendance than before.
So `discrepancy = rating - vote`.


