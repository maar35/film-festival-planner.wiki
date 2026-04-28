# Film details view
This page describes the film properties as displayed on the Film Details page in Django.

The decommissioned C# version is described [here](https://github.com/maar35/film-festival-planner/wiki/Film-Info#functionality-concerning-film-info).

## Overview
The Film Details page features the following:
- The page title is a link to the film webpage.
- Display [simple film properties](https://github.com/maar35/film-festival-planner/wiki/Film-Details-View#simple-properties) (mandatory as well as non-mandatory).
- Maintain [user ratings](https://github.com/maar35/film-festival-planner/wiki/Film-Details-View#user-ratings).
- Display links to [screened films](https://github.com/maar35/film-festival-planner/wiki/Film-Details-View#screened-films) when applicable.
- Display links to [combination programs](https://github.com/maar35/film-festival-planner/wiki/Film-Details-View#combination-programs) that screen the film when applicable.
- An interactive list of the [screenings of the film](https://github.com/maar35/film-festival-planner/wiki/Film-Details-View#screened-films).
- An interactive list of the [screenings of combination programs](https://github.com/maar35/film-festival-planner/wiki/Film-Details-View#screened-films) that screen the film when applicable.
- Allow to manage [alternative titles](https://github.com/maar35/film-festival-planner/wiki/Film-Details-View#alternative-titles).

## Alternative titles
If the film has [alternatieve titles](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities#combine-titles-that-refer-to-the-same-film), these are listed as links above the simple details.
There is a link to a page where alternate titles can be managed.

When no alternative titles exist, the maintenance link wil be at the bottom of the page.

## Screened films
If the film is a combination program, it's [screened films](https://github.com/maar35/film-festival-planner/wiki/Film-Info#screened-films) are listed as links.

## Combination programs
If the film is screened in one or more [combination programs](https://github.com/maar35/film-festival-planner/wiki/Film-Info#combination-programs), the programs are listed as links.

## Simple properties
- Duration
- [Description](https://github.com/maar35/film-festival-planner/wiki/Film-Info#short-description)
- [Article](https://github.com/maar35/film-festival-planner/wiki/Film-Info#article)
- Section
- [Subsection](https://github.com/maar35/film-festival-planner/wiki/Film-Info#subsection)
- Subsection description
- [Reviewer](https://github.com/maar35/film-festival-planner/wiki/Reviewers#reviewers-page)
- [Medium category](https://github.com/maar35/film-festival-planner/wiki/Film#medium-category)
- Sort title
- Title language
- Film ID (unique per festival)
- Film Primary Key
- Rating count
- Extra properties as found on the film website (metadata)

## User ratings
A table of ratings of the film is displayed for selected filmfans (those for whom the planning will be used).

The current user can maintain his or her own rating.

You might be interested in the [differences between the C# and Django versions](https://github.com/maar35/film-festival-planner/wiki/Film-Rating-Dialog-Responsibilities#allow-rating-management).

## Screening lists
A table lists all screenings of the film, with links to the Day Schema and the [Screening Details](https://github.com/maar35/film-festival-planner/wiki/Screening-Details-View#responsibilities-of-the-screening-details-view) pages.

If the film is screened in one or more combinations, the screenings of each combination are listed.

