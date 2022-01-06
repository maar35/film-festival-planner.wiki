# Functionality concerning Film Info
## Accessing Film Info
Film Info is displayed in the [Film Info Dialog](https://github.com/maar35/film-festival-planner/wiki/Film-Info-Dialog-Responsibilities). This is called form the following places.
* From the [Screening View]() (Daily Program View)
* From the [Screening Info dialog](https://github.com/maar35/film-festival-planner/wiki/Screening-Info-dialog-responsibilities)
* From the [Film Ratings dialog](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities)

## Film Info elements
* Short description
* More elaborate article
* Screened films if the film is a combination program
  - Screened Films are linked to a "regular" film, but contain more specific information:
    - Title
    - Description
    - Screened Film Type
      - Indicates the role in a combination, e.g. *Screened Before* or *Part of Combination Program*
      - Used to display this role in when Film Info is displayed
* Combination programs in which the film is screened