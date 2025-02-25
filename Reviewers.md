# Reviewers Page
The Reviewers page lists reviewers of films from the current festival.
This state can be toggled with all festivals (at the moment that's IFFR only, as from the 2024 edition).

**Reviewers** play an important role in a film fan's estimate of pre-attendance **ratings**.
To quantify that role, we introduced post-attendance counterparts, **votes**.

## Terminology
### Introduction
At first, film fans would [give ratings](https://github.com/maar35/film-festival-planner/wiki/Django-Festival-Planner-Web-Project#film-ratings) when preparing for a film festival as to allow the app to plan screenings automatically.

After attendance, festivals often ask you to [vote](https://github.com/maar35/film-festival-planner/wiki/Django-Festival-Planner-Web-Project#votes) for the film you have just seen, mostly as a base for audience awards.

By now, in order to get an idea why pre-attendance **ratings** can differ significantly from such **votes**, the concepts of **vote** and **discrepancy** are introduced in the app.

If possible, **reviewers** of films are read from the festival's web pages as to measure how **ratings**, based on their reviews, differ from the **votes** given after attending the screenings.
Also other means are planned to find reasons for **discrepancies**, such as text mining.

### Summary
In short, the app uses these terms as displayed below.

| Term        | Description |
|-------------|-------------|
| Reviewer    | Reviews festival films |
| Rating      | A pre-attendance judgement of a film, allowing the app to plan a festival |
| Vote        | A post-attendance judgement of a film, meant to see what went wrong when the rating and the vote for the same film differs a lot |
| Judgement   | General term to catch both ratings and votes |
| Discrepancy | In the app, the difference between pre- and post-attendance judgements is called **discrepancy**. A negative discrepancy means that a film was judged higher after attendance than before. So `discrepancy = rating - vote` |

## Layout
Per reviewer (listed vertically) the following statistics are displayed.
- **#Films** reviewed by this reviewer.
- **#Judged**, number of reviewed films that were judged by one or more film fans.
- **Discrepancy avg**, average judgement discrepancy for all fans.
- Per film fan:
  - **_Fan_ #judged**.
  - **_Fan_ discrepancy avg**.
  - **_Fan_ discrepancy min/max**.

## View states
The reviewers page (or view) has four states, toggled through links just above the table and one in the **#Judged** column header.

In order to better see the [effect of previous reviewer analysis](https://github.com/maar35/film-festival-planner/wiki/Reviewers/#advantage-of-displaying-one-festival), the view is initially filtered to see the current festival's reviewers.
The link just above table allows to toggle between:
- Hiding other festivals than the current festival.
- Displaying reviewers of all festivals.

To have a compact, distraction-free view, initially only viewers are displayed who have reviewed films that were rated and voted.
The link in the **#Judged** header toggles between these states:
- Hiding reviewers who have no films judged by our film fans, sorted by average difference between ratings and votes.
- Displaying all reviewers, sorted by reviewer.

### Advantage of displaying one festival
The first year, reviewers performance is calculated as function of [pre- and post-attendance judgements](https://github.com/maar35/film-festival-planner/wiki/Reviewers#terminology), which is useful for the next years pre-attendance judgements.
This also means that when filling pre-attendance judgements in the second year, they will be corrected by what was concluded the previous year.
In the "all festivals" state, the second year reviewer performance is not calculated from the judgements of that year, but from all judgements. So what users didn't know in their pre-attendance judgments the previous year is still in the formula, what could make the third year pre-attendance judgements less precise.

## Details dropdown
Furthermore, hovering over the name of a reviewer with judged films displays the reviewer's details dropdown.

The details dropdown displays **rating**, **vote** and **discrepancy**, per **fan** per **reviewed film**.


