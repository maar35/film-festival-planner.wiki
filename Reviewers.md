# Reviewers Page
The Reviewers page lists reviewers of films from all festivals (at the moment that's IFFR 2024 only).

**Reviewers** play an important role in a film fan's estimate of pre-attendance **ratings**.
To quantify that role, we introduced post-attendance counterparts, **votes**.

## Terminology
### Introduction
At first, film fans would give **ratings** when preparing for a film festival as to allow the app to plan screenings automatically.

After attendance, festivals often ask you to **vote** for the film you have just seen, mostly as a base for audience awards.

By now, in order to get an idea why pre-attendance **ratings** can differ significantly from such **votes**, the concepts of **vote** and **discrepancy** are introduced in the app.

If possible, **reviewers** of films are read from the festival's web pages as to measure how **ratings**, based on their reviews, differ from the **votes** given after attending the screenings.
Also other means are planned to find reasons for **discrepancies**, such as text mining.

### Summary
In short, the app uses these terms as displayed below.

|Term         |Description|
|-----------|-----------|
| Rating      | A pre-attendance judgement of a film, allowing the app to plan a festival |
| Vote        | A post-attendance judgement of a film, meant to see what went wrong when the rating and the vote for the same film differs a lot |
| Judgement   | General term to catch both ratings and votes |
| Discrepancy | In the app, the difference between pre- and post-attendance judgements is called **discrepancy**. A negative discrepancy means that a film was judged higher after attendance than before. So `discrepancy = rating - vote` |
| Reviewer    | Reviews festival films |

## Layout
Per reviewer (listed vertically) the following statistics are displayed.
- **#Films** reviewed by this reviewer.
- **#Judged**, number of reviewed films that were judged by one or more film fans.
- **Discrepancy avg**, average [judgement discrepancy](https://github.com/maar35/film-festival-planner/wiki/Reviewers#discrepancy) for all fans.
- Per film fan:
  - **_Fan_ #judged**.
  - **_Fan_ discrepancy avg**.
  - **_Fan_ discrepancy min/max**.

## View states
The reviewers page (or view) has two states, toggled through a link in the **#Judged** column.
- Hiding reviewers who have no films [judged](https://github.com/maar35/film-festival-planner/wiki/Django-Festival-Planner-Web-Project/#judgement) by our film fans, sorted by average difference between [ratings](https://github.com/maar35/film-festival-planner/wiki/Django-Festival-Planner-Web-Project/#judgement) and [votes](https://github.com/maar35/film-festival-planner/wiki/Django-Festival-Planner-Web-Project/#votes).
- Displaying all reviewers, sorted by reviewer.

## Details dropdown
Furthermore, hovering over the name of a reviewer, who has reviewed films that were judged by a fan, causes a details dropdown.

The details dropdown displays rating, vote and discrepancy per film fan per reviewed film.


