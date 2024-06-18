# Django Festival Planner Project
The [planner project](https://github.com/maar35/film-festival-planner/wiki/Documentation#planner) includes an interface to allow users to rate films.
It was initially a table view written in C# but is now being migrated to Django.

This page describes the Film Ratings project in Django.

## Responsibilities of the apps within the Festival Planner project
### Admin
Free with Django, this app allows the project administrator to maintain the users and the data in all tables.

### Authentication
Responsible for access of users to the Film Rating apps.

### Festivals
Allows users to switch to their festival of choice.

### Film list
Allows users to [rate the films](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities#responsibilities-of-the-film-rating-dialog) in the current festival.
An admin user can also dump the ratings for use in the C# version.

#### Judgement
Judgements before film attendance is named `rating` in this app,
Judgement after film attendance is named `voting`.

### Votes
Allows users to vote on films after attendance.

### Reviewers
Displays a list of reviewers with the difference between votes and ratings per film fan.

The view has two states:
- Hiding reviewers who have no films judged by our film fans, sorted by average difference between [ratings](https://github.com/maar35/film-festival-planner/wiki/Django-Festival-Planner-Web-Project/_edit#judgement) and [votes](https://github.com/maar35/film-festival-planner/wiki/Django-Festival-Planner-Web-Project/#votes).
- Displaying all reviewers, sorted by reviewer

Furthermore, hovering over the name of a reviewer who has reviewed films that were judged by film fan pops up a detail list.

The detail list displays rating, vote and discrepancy per film fan per reviewed film.

### Sections
Keeps the festival sections and their subsections.

### Theaters
Includes theaters, cities where the theaters are, and theater screens.

Allows to maintain the following properties
- Theater abbreviation
- Theater priority for planning
- Screen abbreviations

### Loader
Responsable for allowing an admin user to
- Load films and ratings
- Load festival sections and subsections
- Load theaters, cities and screens

### Exercises
Where it all began. Only still there to steal code from.