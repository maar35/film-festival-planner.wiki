# Responsibilities of the Film Rating Dialog
The Film Rating Dialog allows the user to pick a film from the complete list of films screened in the festival.
The user can then enter ratings for his- or herself and friends.

The functionality of this dialog is being moved to a Django version.

## Responsibilities
The Film Rating Dialog responsibilities are:
- [Display all films](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities#display-all-films)
- [Allow rating management](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities#allow-rating-management)
- [Save ratings](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities#save-ratings)
- [Redirecting to film information](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities#redirecting-to-film-information)
- [Allow sorting and filtering](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities#allow-sorting-and-filtering)
- [Support finding by typing](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities#support-finding-by-typing)
- [Provide tooltips on controls that may need explanation](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities#redirecting-to-film-information)
- Display the full film info as stored in the app
- [Combine titles that refer to the same film](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities#combine-titles-that-refer-to-the-same-film)
- Undo combining of titles

Of these, the following are included in the Django version.
- [Display all films](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities#display-all-films)
- [Allow rating management](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities#allow-rating-management)
- [Save ratings](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities#save-ratings)
- [Redirecting to film information](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities#redirecting-to-film-information)

New responsibilities, only included in the Django version:
- [Keep all data needed to rate films in a database](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities#keep-data-in-a-database)
- Require that users login in order to rate films
- A regular user is associated with a film fan and can only rate films for that fan
- An admin user can rate for all fans by switching fans, rating films still only possible for the current fan
- Support loading films and ratings from the festival data directories
- Keep films and ratings for multiple festivals

### Display all films
Films are displayed with title, duration, number of screenings, subsection, ratings and description.

### Allow rating management
  - Allows entering and changing ratings of all registered film fans
  - Ratings are checked to be correct when ending editing
  - Multiple films can be combined as to guarantee that they have the same ratings
    - Useful if one film has multiple names, like _Riders of Justice_ and _Opening Film: Riders of Justice_
  - Combined films can be uncombined

### Save ratings
When a rating is changed, the title of the `Done` button changes to `Save`.
The `save` button saves ratings and writes `RatingsSheet.csv`.
Also, a user notification is generated.

### Redirecting to film information
- Provide a link to the selected film's website
- Display all [Film Info](https://github.com/maar35/film-festival-planner/wiki/Film-Info#film-info-elements) that is stored by the loader.  This done by activating the [Film Info Dialog](https://github.com/maar35/film-festival-planner/wiki/Film-Info-Dialog-Responsibilities)

### Allow sorting and filtering
- All columns can be sorted except Description
- Films without screenings can be filtered out
- Films with the same subsection can be selected by clicking on the subsection label.
  When filtering is on, clicking the subsection label will make all films visible again.

### Support finding by typing
Type match is supported by two methods:
- The entire film title is matched by typing a few keys
- Words in the film titles are matched by typing a fes keys

A checkbox allows switching between the two methods.

### Provide tooltips on controls that may need explanation
For the time being, only the *Visit Website* button has it, plus the *Subsection Labels*

### Combine titles that refer to the same film
Different titles that refer to the same film can be combined into one film, e.g. "Riders of Justice" and "Opening Night: Riders of Justice"

### Keep data in a database
All data that is handled with Django code should be in a database. In the process, also C# code should use that database.
