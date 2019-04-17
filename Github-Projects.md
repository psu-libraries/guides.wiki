# Workflow

Tickets start off in the backlog, are pointed, and make their way to the Ready column. From there, they go to In Progress when we're actively working on them. Tickets can be assigned to multiple people or get passed around as needed. Once there is a PR, the PR ticket goes in the column. When the PR is merged, it should automatically go into Review.

The developer will need to move any corresponding tickets into the Review column once all the required PRs have been merged. It may take multiple PRs until a ticket is ready for review. As tickets are reviewed, usually during the retro, they are moved to the Done column where they tickets are closed.

# Columns

## Backlog

Any new ticket which has usually not be added to a specific sprint or milestone.

Automation Preset: To Do

* Newly added issues go here
* No reopened issues
* No PRs

## Pointed

Once the ticket has points assigned to it from a pointing session, it's moved here.

Automation: none

## Blocked

Tickets that are blocked by other tickets or processes.

Automation: none

## Ready

Tickets slated for the current sprint or are otherwise ready to be actively worked on.

Automation: none

## In Progress

Tickets that actively being worked on.

Automation Preset: In progress

* Move issues here when reopened
* No PRs are moved here

## PR

Only PRs go here, no issues.

Automation Preset: In progress

* No issues go here
* All PRs are moved here

## Review

Tickets and PRs that need to be reviewed by team in order to verify the issue is resolved. This typically happens during a retro session or other meeting where the merged code is deployed to the QA environment and tested manually.

Automation Preset: Done

* No issues are automatically moved here
* Any closed PR should be moved here

## Done

Once a ticket or PR is reviewed and determined to resolve the underlying issue, it's moved to the Done column and the ticket is closed.

Automation Preset: Done

* All closed issues are automatically moved here
* No PRs are automatically moved here
