# Overview
This document covers the developer workflow from being assigned a story to moving it to completed/done. The diagram below shows the high-level pillars of the workflow. Below the diagram are more details for each step. This document may not cover every detail and could be adjusted in the future, so verify with the team if you are uncertain or have concerns about specific steps.

```mermaid
graph TD;
    A[Assigned Story];
    A --> B[Create Branch & Complete Story];
    B --> D[Open Pull Request];
    D --> E[Receive Approval];
    E --> F[QA Review Required?];
    F -->|No| G[Merge Pull Request & Deploy];
    G ---> M;
    F -->|Yes| H[QA Approval];
    H --> |Approved| I[PO Approval];
    H -->|Deficiencies Found| L[Address Deficiencies];
    L --> H;
    I -->|Approved| J[Merge Pull Request & Deploy];
    I -->|Deficiencies Found| K[Address Deficiencies];
    K --> I;
    J --> M[Story Moved to Done];
```

## Assigned Story
Once you are assigned a story in Jira you will be responsible for stewarding it to completion. This means managing the story in Jira as well as the corresponding code via GitHub.

Update the story status to **In Progress**

## Create Branch & Complete Story
Create a branch off of `main` with a name of your choosing. It's best to have the latest commit from main (ie. `git pull` on `main` before making a branch). The team has adopted using a concise description of the story with all lowercase and kebob case. 

Example(s):
`fix-dashboard-layout`
`email-confirmation`

Branches should be deleted after merged with main so there should generally be no name conflicts.

## Open Pull Request
Once you've completed the story, create a Pull Request in GitHub. The Pull Request should be merging your branch into `main`. Follow the Pull Request template for the description. **Important Note: Pull Request titles should follow [semantic commit message](https://semantic-release.gitbook.io/semantic-release#commit-message-format) convention.** This will automatically be used for release notes.

Update the story status to **In Review**

### Assign Reviewers
You are responsible for obtaining approval from peer developers. At least one developer approval is needed before merging. The team usually assigns multiple developers and often receives more than one approval. As you learn the team and codebase use your judgement and try to target developers who may have specific domain knowledge with the section of the codebase you are working on.

During this phase it's best to keep your branch updated with `main` and keep the build passing.

### Verify Build Passes
There are several checks and actions that will kickoff when a new Pull Request is opened and new commits are made. Keep an eye on these and remedy any issues that are flagged.

## Receive Approval from Peer Developers
Once your Pull Request is approved and all checks are passing, move on to the Quality Assurance (QA) phase.

## QA Process
Generally all stories and pull requests require QA approval. There are some circumstances where it is not required. Small non-material changes to the codebase (formatting, configs) and documentation updates may **sometimes** be omitted from QA process. In any case, verify with the team that you believe your story or pull request should be omitted from QA.

**If QA is omitted, skip to Pull Request Merged & Deployed section**

### QA Approval
Add the deployed branch preview URL to the ticket and update the story status to **Available for Testing**

Work with the QA team as needed to help answer any questions or provide guidance.

### QA Deficiencies
If QA has findings they will be reported via Jira and/or messaging. Remedy all feedback and update the Pull Request. Code changes should be re-reviewed by at least one developer.

Once remedies have been made, re-submit to the QA team.

## PO Process
Similar to the QA process, all stories generally require PO approval. In some circumstances it may be omitted. Work with the team if you believe it does not require PO approval.

If PO approval is omitted, skip to Pull Request Merged & Deployed section

### PO Approval
Update the story status to **Ready for Approval**

Work with relevant team members to coordinate a time for PO Approval.

### PO Deficiencies
If PO has findings, document them in Jira. Then remedy all feedback and update the Pull Request. Code changes should be re-reviewed by at least one developer.

Once remedies have been made, re-submit for PO Approval.

## Merge Pull Request & Deploy
Once all required approvals are received, merge your Pull Request into `main`. Once merged, GitHub actions will generate a "Deploy to VAL" Pull Request. Merging this Pull Request will deploy all non-deployed commits in `main` to VAL. 

## Story Moved to Done
Verify all sub-tasks in the story are marked **Done** then mark the original story to **Done** status. 🎉 