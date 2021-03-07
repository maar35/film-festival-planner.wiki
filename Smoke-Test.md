Check if the following actions work as expected.
Use controls, keyboard equivalents and menu items randomly.

### Day Schemes

#### General
1. Navigate to another day
1. Click to open a Screening Info dialog
1. Go to another screening of the same film
1. Click the Film Info button
1. Close the popover and the dialog using `esc`

#### Movable Screenings
1. Recognize an on-demand screening by its availability bar in the click pad
1. Move the on-demand screening one day
1. Move an on-demand screening within the day
1. Try to move an on-demand screening beyond its availability window
1. Try to move an on-line screening (which is not on-demand)

### Planning
1. Open the Planner dialog
1. Create a planning if not existing
1. Open the Not Planned Films Analyser
1. Outline a Film
1. Outline all screenings to that film - only attended screenings should be displayed
1. Go to one of the displayed screenings
1. From the Screening Info dialog, go to another screening
1. Close the Screening Info and Analyser dialogs

### Film Rating Dialog

#### General
1. Open the Film Ratings dialog
1. Scroll horizontal and Vertical to see that all descriptions are filled
1. Select a film by starting to type its title (preferably one with only 0-ratings)
1. Hit `enter` to activate a rating field - Controls should remain enabled as they were
1. Start typing - Controls should be disabled
1. Hit `esc` - Controls should be re-enabled
1. Hit `tab` a few times, enter a valid new rating and hit `tab` again - Controls should be disabled and re-enabled
1. Update a rating with an illegal value - alert should be given in any way that editing is ended

#### Combine Titles
1. Select multiple films and combine the titles
1. Get film info from the resulting title
1. Go to a screening of the combined title, which is not the standard title - the rating should be the same for all combined films
1. Open the Film Ratings dialog again
1. Uncombine the combined titles - film ratings should be the same as before combining

#### Download Film Info
1. Select all films
1. The Download Film Info button should still be disabled
