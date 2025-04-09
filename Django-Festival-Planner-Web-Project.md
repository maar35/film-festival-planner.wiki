# Django Festival Planner Project
This page describes the responsibility of the apps in the Django project.

## Migration
The old C# version is being replaced by the Django project described below.

The C# views below are being implemented in Django right now.
- The [Film Rating View](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities#responsibilities-of-the-film-rating-dialog) which includes an interface to allow users to rate films.
- The [Screening Day Schema](https://github.com/maar35/film-festival-planner/wiki/Main-View#daily-screenings-view) where the screenings of a festival day are visualized.

## Responsibilities of the apps within the Festival Planner project
### Admin
Free with Django, this app allows the project administrator to maintain the users and the data in all tables.

### Authentication
Responsible for access of users to the Film Rating apps.

### Availabilities
Responsible for [maintenance of fan availability](https://github.com/maar35/film-festival-planner/wiki/Availabilities#responsibilities-of-the-availabilities-page) on festival days.

### Festivals
Allows users to switch to their festival of choice.

### Films
This app includes film details, allows fans to judge films [before](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities#responsibilities-of-the-film-rating-dialog) and [after](https://github.com/maar35/film-festival-planner/wiki/Reviewers#summary) attendance.

All responsibilities:
- [Film details view](https://github.com/maar35/film-festival-planner/wiki/Film-Info-Dialog-Responsibilities#django-version).
- Allow users to [rate the films](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities#responsibilities-of-the-film-rating-dialog) before attendance and plan a festival program.
- Allow users to [vote on films](https://github.com/maar35/film-festival-planner/wiki/Reviewers#summary) after attendance
- Display a [list of reviewers](https://github.com/maar35/film-festival-planner/wiki/Reviewers#reviewers-page) with the difference between votes and ratings per film fan.
- An admin user can dump the ratings for use in the C# version.
- An admin user can switch to another fan as to represent that fan while judging films.

### Screenings
The `screenings` app includes a day schema view, a screening details view, a planner view and a calendar view.

Responsibilities are:
- Visualize screenings in the Day Schema
- Provide screening details
- Display all screenings of the screened film
- Manage attendances an tickets
- Provide a view to automatically plan screenings of a festival
- Support to make calendar items of all attended screenings of a festival


#### Day Schema
The main view displays a time scale horizontally and a list of screens vertically, creating a canvas to visualize screenings by screen, starttime and duration.

The daily screenings schema view now supports:
- Visualized screenings.
- Visualize fan availability.
- Each screening has a link to its detail view.
- [Attendance colors](https://github.com/maar35/film-festival-planner/wiki/Attendance-Status#attendance-status).
- Selecting screenings (rudimentarily).
- Extensive details of the selected screening.

#### Screening details
The screening details view responsibilities:
- Display screening details.
- Allow screening attendance to be maintained.
- Display all screenings of the film.

### Sections
Keeps the festival sections and their subsections.

### Theaters
Includes theaters, cities where the theaters are, and theater screens.

Allows to maintain the following properties:
- Theater abbreviation.
- Theater priority for planning.
- Screen abbreviations.

### Loader
Responsable for allowing an admin user to
- Load films and ratings.
- Load festival sections and subsections.
- Load theaters, cities and screens.
- Load screenings..

### Exercises
Where it all began. Only still there to steal code from.