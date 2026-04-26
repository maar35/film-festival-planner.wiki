# Film details view
**This page is under construction**

This page describes the film properties as displayed on the Film Details page in Django.

The decommissioned C# version is described [here](https://github.com/maar35/film-festival-planner/wiki/Film-Info#functionality-concerning-film-info).

## Overview
The Film Details page feature the following:
- Display [simple film properties](https://github.com/maar35/film-festival-planner/wiki/Film-Details-View#simple-properties) (mandatory as well as non-mandatory).
- Display [user ratings](https://github.com/maar35/film-festival-planner/wiki/Film-Details-View#user-ratings).
- Allow to maintain the current user's rating.
- Display links to [screened films](https://github.com/maar35/film-festival-planner/wiki/Film-Details-View#screened-films) when applicable.
- Display links to [combination programs](https://github.com/maar35/film-festival-planner/wiki/Film-Details-View#combination-programs) that screen the film when applicable.
- An interactive list of the [screenings of the film](https://github.com/maar35/film-festival-planner/wiki/Film-Details-View#screened-films).
- An interactive list of the [screenings of combination programs](https://github.com/maar35/film-festival-planner/wiki/Film-Details-View#screened-films) that screen the film when applicable.
- A link to the [Alternative Titles page](https://github.com/maar35/film-festival-planner/wiki/Film-Details-View#alternative-titles).
- Links to alternative titles when applicable.

## Alternative titles
If the film has alternatieve titles, these are listed as links.

When no alternative titles exist, a link allows to create them.

## Screened films
If the film is a combination program, it's screened films are listed as links.

## Combination programs
If the film is screened in one or more combination programs, the programs are listed as links.

## Simple properties
- Duration
- Description
- Article
- Section
- Subsection
- Subsection description
- Reviewer
- Medium category
- Sort title
- Title language
- Film ID (unique per festival)
- Film Primary Key
- Rating count
- Extra properties as found on the film website (metadata)

## User ratings

## Screening lists
A table lists all screenings of the film, with links to the Day Schema and the [Screening Details](https://github.com/maar35/film-festival-planner/wiki/Screening-Details-View#responsibilities-of-the-screening-details-view) pages.

If the film is screened in one or more combinations, the screenings of each combination are listed.

