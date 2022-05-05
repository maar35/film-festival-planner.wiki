# Smoke test
At the time of this writing, this looks more like a regression test than a smoke test.
The plan is to start transferring items from this page to the [Regression Test](https://github.com/maar35/film-festival-planner/wiki/Regression-Test) page.

## Procedure
Check if the following actions work as expected.
Use controls, keyboard equivalents and menu items randomly.

### Day Schemes

#### General
1. Navigate to another day
1. Open a Screening Info dialog
1. Go to another screening of the same film
1. Display the Film Info
1. Close the popover and the dialog

#### Movable Screenings
1. Recognize an on-demand screening by its availability bar in the click pad
1. Move the on-demand screening one day
1. Move an on-demand screening within the day
1. Try to move an on-demand screening beyond its availability window
1. Try to move an on-line screening (which is not on-demand)

### Planning
1. Open the Availability dialog
1. Make sure some days are unavailable for the film fan we are planning for.
1. Open the Planner dialog
1. Create a planning if not existing
1. Check if the availability is respected
1. Open the Not Planned Films Analyser
1. Outline a Film
1. Outline all screenings to that film - only attended should be displayed
1. Go to one of the displayed screenings
1. From the Screening Info dialog, go to another screening
1. Close the Screening Info dialog

### Film Rating Dialog

#### General
1. Open the Film Ratings dialog
1. Sort by a rating (or by anything else than Name).
1. Select one or more films, among which at least one film with screenings
1. Switch on Hide Screeningless Films - Films with no screenings should disappear
1. Selected films with screenings should remain selected
1. Sorting order should not be effected
1. Click on the `Film` menu. At the bottom one of `Combination Program(s)`, `Screened Films` or `No combinations involved` must be present
1. If not exactly one film is selected or if the Film Rating Dialog is not visible, the extra menu item(s) in `Film` should not be present.

#### Ratings
1. Sort by Film title
1. Select a film by starting to type its title (preferably one with only 0-ratings)
1. Hit `enter` to activate a rating field - Controls should remain enabled as they were
1. Start typing - Controls should be disabled
1. Hit `esc` - Controls should be re-enabled
1. Enter a valid new rating and commit - Controls should be disabled and re-enabled
1. Update a rating with an illegal value - alert should be given in any way that editing is ended

#### Combine Titles
1. Select multiple films that have screenings and combine the titles
1. Get film info from the resulting title
1. Go to a screening of the combined title, which is not the standard title - the rating should be the same for all combined films
1. Open the Film Ratings dialog again
1. Uncombine the combined titles - film ratings should be the same as before combining

#### Visit Film Web Site
1. Select multiple films
1. The Visit Film Web Site button should be disabled
1. Select one film
1. The Visit Film Website button should be active
1. The Visit Film Website button should have a tool tip that mentions the selected film
1. Open a website from either the Rating Dialog, a Day Scheme, the Film Info dialog, the Screening Info dialog or the Analyzer dialog

## Saving
1. Check that ratings are automatically saved when committing the Film Rating dialog
1. Check that availability is automatically saved when committing the Availability dialog
1. Check if explicitly saving from the `File` Manu works as expected.
