# Workflow

![Workflow diagram](https://github.com/psu-stewardship/guides/raw/master/images/github_projects_workflow.png)

There are two types of cards: tickets and PRs. The ticket card corresponds to the issue in Github, and PR cards are created when a PR is opened. Typically, there is one PR card per ticket card when a pull request is opened to resolve the issue that the ticket card is referencing. However, it some case you might have a PR card without a corresponding ticket card, and vice-versa. There can also be multiple PR cards per ticket card, depending on how many pull requests are opened to resolve a particular issue. Regardless, each type of card will move through the workflow.

Tickets start off in _Backlog_, are pointed, and make their way to the _Ready_ column. From there, they go to _In Progress_ when we're actively working on them. Tickets can be assigned to multiple people or get passed around as needed. Once there is a pull request, the PR card should appear in the _PR_ column. When it's merged, it should automatically go into _Review_.

Once the pull request is merged and the PR card is in the _PR_ column, the developer will need to move any corresponding ticket cards into _Review_. It may take multiple pull requests until a ticket is ready for review. When everything is ready for review, the _Review_ column should have all the ticket and PR cards. As tickets are reviewed, usually during the retro, they are moved to the _Done_ column along with any corresponding PR cards.

In some cases, there is a PR card without a ticket card. For example, a one-off fix might not be a Github issue and therefore would not have a ticket card. In that case, the PR card gets reviewed like everything else and is moved the _Done_ column. 

# Columns

Additional columns may be present, such as _Refinement_ or others as needed for a more project-specific workflow, but the following should be considered required.

## Backlog

Any new ticket which may or may not be added to a specific sprint or milestone.

Automation Preset: To Do

* Newly added issues go here
* No reopened issues
* No PRs

## Pointed

A ticket with points assigned to it.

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

Tickets and PRs that need to be reviewed by the team in order to verify the issue is resolved. This typically happens during a retro session or other meeting where the merged code is deployed to the QA environment and tested manually.

Automation Preset: Done

* No issues are automatically moved here
* Any closed PR should be moved here

## Done

Once a ticket or PR is reviewed and determined to resolve the underlying issue, it's moved to the Done column and the ticket is closed.

Automation Preset: Done

* All closed issues are automatically moved here
* No PRs are automatically moved here
