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
1. Open the [Not Planned Films Analyzer](https://github.com/maar35/film-festival-planner/wiki/Menus-of-the-Planner#analyzer)
1. Outline a Film
1. Outline all screenings to that film - only attended should be displayed
1. Go to one of the displayed screenings
1. From the Screening Info dialog, go to another screening
1. Close the Screening Info dialog

### Film Rating Dialog

#### General
1. Open the Film Ratings dialog
1. Sort by a rating (or by anything else than Name)
1. Select one or more films, among which at least one film with screenings
1. Switch on Hide Screeningless Films - Films with no screenings should disappear
1. Selected films with screenings should remain selected
1. Sorting order should not be effected
1. Sort by Film title
1. Select a film by starting to type its title
1. Click on the `Film` menu. At the bottom one of `Combination Program(s)`, `Screened Films` or `No combinations involved` must be present
1. If not exactly one film is selected or if the Film Rating Dialog is not visible, the extra menu item(s) in `Film` should not be present

#### Ratings
Rating management is now moved to the Django app.
1. Open the Film Ratings dialog
1. In the Django app add, change or delete one or more ratings
1. In the Film Ratings dialog sort ratings of the user of whom ratings were changed
1. Select one or more films, among which preferably a film with changed ratings
1. Reload the ratings.
1. Selected films with screenings should remain selected
1. Sorting order should not be effected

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
Unsaved work is saved when closing a dialog or quitting the app.
1. Check that availability is automatically saved when committing the Availability dialog
1. Check that screening info is saved when attendances or tickets status is changed in the Screening Info dialog
1. Check that screening info is saved when combining or uncombining films in the Film Ratings dialog
1. Change screening info from the Main view (Day Scheme)
1. Open the Screening Info dialog or the Film Ratings dialog and change more screening info
1. Check that the Document Edited indicator in the Main view is switched off when the dialog saves the screening info
1. Check if explicitly saving from the `File` menu works as expected.
