In the end, here will be descriptions of test, review and deploy procedures.

## Test Procedure
Testing in this project means that before reviewing, the committed code is tested on my Mac mini and my MacBook Air.
Code to de tested will be cloned to the `test` branch, which is remote-tracking from both machines.
In subsequent phases (go back on failure of a step):
1. Developer works on an issue.
1. Developer tests his work.
1. Developer checks all requirements in Github.
1. Developer commits the changes and pushes the commit to origin.
1. Developer uses `bash` script `push_to_test` to clone the working branch to the `test` branch.
1. Developer uses `git pull` to get the code to be tested on the other machine.
1. Developer tests his work on the other machine.
1. Developer creates a pull request in Github
1. Developer links the pull request to the issue.
1. Developer reviews the changes.
1. Developer follows-up requested modifications.
1. Developer resolves the conversations.
1. Developer merges the pull request into the `master` branch.
1. Github Automation will move the pull request and the issue to `Done`.

A procedure to create a test plan may be added later.
Also the procedure could be extended to include Hot Fixes, Feature Branches and solving technical debt.