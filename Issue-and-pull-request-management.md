How does issue and pull-request management 

```mermaid
stateDiagram-v2
    [*] --> OpenIssue
    OpenIssue --> Question: User is asking a question or did not provide needed information
    OpenIssue --> Bug: This is a bug
    Bug --> BugDuplicate: This is a duplicate
    BugDuplicate --> IssueClosed: label "duplicate" and add it to the milestone "x.y.z" and post "Duplicate of #number"
    Question --> UserFeedback: Wait for user to answer questions
    UserFeedback --> Bug: label as "bug" and "affects/x.y"
    Bug --> Reproduced: label "confirmed/x.y" and add it to the milestone "x.y.z" if it blocks the release
    UserFeedback --> IssueClosed: Fixed or answered
    Reproduced --> NewPullRequest: A pull-request has been made
    NewPullRequest --> ApprovedPullRequest: A pull-request was approved
    NewPullRequest --> ApprovedPullRequest: Check linked issue has label "has-pr"
    ApprovedPullRequest --> MergedPullRequest: A pull-request was merged, remove label "affects/x.y" and "confirmed/x.y" and set the milestone "x.y.z"
    MergedPullRequest --> IssueClosed: A pull-request was merged, remove label "affects/x.y" and "confirmed/x.y" and set the milestone "x.y.z"
    IssueClosed --> [*]

```
