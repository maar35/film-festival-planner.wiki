# Regression test of the Planner

### Technical note
Tests are being transferred from the [smoke test](https://github.com/maar35/film-festival-planner/wiki/Smoke-Test) page got this page, so that in the end we have a few good smoke tests and a covering set of regression tests.

New tests should be included on this page initially.

### Test procedure
As in the [smoke test](https://github.com/maar35/film-festival-planner/wiki/Smoke-Test), randomly use menu items, buttons and keyboard shortcuts to activate the required actions.

## Alerts tests
1. Pick at least 5 combinations of [screening warnings](https://github.com/maar35/film-festival-planner/wiki/Alerts#screening-warnings) and [ticket problems](https://github.com/maar35/film-festival-planner/wiki/Alerts#ticket-problems)
1. For each combination
   1. Check the labels or tool tips of the toolbar items Screening Warnings and Ticket Problems as to indicate the correct numbers of alert situations
   1. Start the [Warnings dialog](https://github.com/maar35/film-festival-planner/wiki/Alerts#warnings-dialog) and check if the summary on top indicates the correct numbers of alert situations
   1. Inspect the screening list in the [Warnings dialog](https://github.com/maar35/film-festival-planner/wiki/Alerts#warnings-dialog)
1. In the [Warnings dialog](https://github.com/maar35/film-festival-planner/wiki/Alerts#warnings-dialog), click a screening
1. The screening should become visible and it's [Screening Info dialog](https://github.com/maar35/film-festival-planner/wiki/Screening-Info-dialog-responsibilities) should appear
1. Within the [Screening Info dialog](https://github.com/maar35/film-festival-planner/wiki/Screening-Info-dialog-responsibilities), repair an alert situation
1. Check that [these elements](https://github.com/maar35/film-festival-planner/wiki/Regression-Test#verify-updating-of-ui) are instantaneously updated
1. Select a screening with an alert situation and trigger the [Warnings dialog](https://github.com/maar35/film-festival-planner/wiki/Alerts#warnings-dialog)
1. The selected screening should be visible in the scrollview
1. Resolve a [ticket problem](https://github.com/maar35/film-festival-planner/wiki/Alerts#ticket-problems) of a screening in the current [daily schema](https://github.com/maar35/film-festival-planner/wiki/Main-View#daily-schema) using the `Tickets` checkboxes
1. Check that [these elements](https://github.com/maar35/film-festival-planner/wiki/Regression-Test#verify-updating-of-ui) are instantaneously updated 
1. Resolve a [ticket problem](https://github.com/maar35/film-festival-planner/wiki/Alerts#ticket-problems) of a screening that is not visible in the current [daily schema](https://github.com/maar35/film-festival-planner/wiki/Main-View#daily-schema) using the `Tickets` checkboxes
1. Check that [these elements](https://github.com/maar35/film-festival-planner/wiki/Regression-Test#verify-updating-of-ui) are instantaneously updated
1. Go to the fixed screening by clicking it, and verify if it is fixed in it's daily schema
1. Resolve all alert situations
1. The Screening Warnings and Ticket Problems toolbar items should be disabled and correctly display the situation in labels and tool tips.
1. In the `Screenings` menu, the `Show Screening Warnings` menu item should be disabled.

### UI elements that should update instantaneously
1. Screenings within the [Screening Info dialog](https://github.com/maar35/film-festival-planner/wiki/Screening-Info-dialog-responsibilities)
1. The labels of the toolbar items
1. Screenings in the [day view](https://github.com/maar35/film-festival-planner/wiki/Main-View)

## Planning
1. Open the [Availability dialog](https://github.com/maar35/film-festival-planner/wiki/Menus-of-the-Planner#fan-availability)
1. Make sure some days are unavailable for the film fan we are planning for.
1. Open the Planner dialog
1. Create a planning if not existing
1. Check if the availability is respected
1. Open the [Not Planned Films Analyzer](https://github.com/maar35/film-festival-planner/wiki/Menus-of-the-Planner#analyzer)
1. Outline a Film
1. Outline all screenings to that film - only ones with [attendance status](https://github.com/maar35/film-festival-planner/wiki/Attendance-Status#attendance-status) `attended` and `need tickets` should be displayed
1. Outline films to see if a screening could not be planned because `Me` is not available (see [screening label colors](https://github.com/maar35/film-festival-planner/wiki/Attendance-Status))
1. Go to one of the displayed screenings
1. From the Screening Info dialog, go to another screening
1. Close the Screening Info dialog
