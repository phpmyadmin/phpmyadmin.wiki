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

### Sorting out filters

#### Issues

The [following issues](https://github.com/phpmyadmin/phpmyadmin/issues?q=is%3Aissue+is%3Aclosed+no%3Amilestone+-label%3Aquestion+-label%3Ainvalid+-label%3Aduplicate+-label%3A%22waiting+on+upstream%22+-label%3Ainfrastructure+-label%3Apackaging+-label%3Adocumentation+-label%3Aundecided+sort%3Aupdated-desc++updated%3A%3E%3D2021-12-31+created%3A%3E%3D2021-01-01+) should have a milestone:
```
is:issue is:closed no:milestone -label:question -label:invalid -label:duplicate -label:"waiting on upstream" -label:infrastructure -label:packaging -label:documentation -label:undecided sort:updated-desc  updated:>=2021-12-31 created:>=2021-01-01 
```

The [following unassigned issues](https://github.com/phpmyadmin/phpmyadmin/issues?q=is%3Aissue%20is%3Aclosed%20no%3Amilestone%20-label%3Aquestion%20-label%3Ainvalid%20-label%3Aduplicate%20-label%3A%22waiting%20on%20upstream%22%20-label%3Ainfrastructure%20-label%3Apackaging%20-label%3Adocumentation%20-label%3Aundecided%20sort%3Aupdated-desc%20updated%3A%3E%3D2021-12-31%20created%3A%3E%3D2021-01-01%20no%3Aassignee) should have a milestone.

##### Needing triage

- The following issues: [need triage](https://github.com/phpmyadmin/phpmyadmin/issues?q=is%3Aopen+no%3Alabel+is%3Aissue)
- The following PRs for master: [need triage](
https://github.com/phpmyadmin/phpmyadmin/pulls?q=is%3Apr+is%3Aopen+base%3Amaster+draft%3Afalse)
- The following PRs for QA_5_2: [need triage](
https://github.com/phpmyadmin/phpmyadmin/pulls?q=is%3Apr+is%3Aopen+base%3AQA_5_2+draft%3Afalse)

#### Pull-requests

- [for master branch](https://github.com/phpmyadmin/phpmyadmin/pulls?q=is%3Apr+is%3Aopen+base%3Amaster+)
- [not for master branch](https://github.com/phpmyadmin/phpmyadmin/pulls?q=is%3Apr+is%3Aopen+-base%3Amaster+)

The [following pull-requests](https://github.com/phpmyadmin/phpmyadmin/pulls?q=is%3Apr+no%3Amilestone+-label%3Ainvalid+-label%3Aduplicate+is%3Aclosed+is%3Amerged+created%3A%3E%3D2019-07-01) should have a milestone:
```
is:pr no:milestone -label:invalid -label:duplicate is:closed is:merged created:>=2019-07-01 
```

##### Needing review by @williamdes

```
is:open is:pr review-requested:williamdes archived:false org:phpmyadmin draft:false
```
[@williamdes PR review requests](https://github.com/pulls?q=is%3Aopen+is%3Apr+review-requested%3Awilliamdes+archived%3Afalse+org%3Aphpmyadmin+draft%3Afalse)

##### Needing review for 5.2

[base: QA_5_2](https://github.com/phpmyadmin/phpmyadmin/pulls?q=is%3Apr+is%3Aopen+base%3AQA_5_2+)

##### Needing review by @mauriciofauth

```
is:open is:pr review-requested:mauriciofauth archived:false org:phpmyadmin draft:false
```
[@mauriciofauth PR review requests](https://github.com/pulls?q=is%3Aopen+is%3Apr+review-requested%3Awilliamdes+archived%3Afalse+org%3Aphpmyadmin+)

##### Branch model

See: https://mermaid.js.org/syntax/gitgraph.html

TODO: finish this graph

```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'base', 'gitGraph': {'rotateCommitLabel': true}} }%%
gitGraph
    branch master
    checkout master
    commit
    commit
    branch QA_5_2
    checkout QA_5_2
    commit
    commit
    checkout master
    merge QA_5_2
    commit
    commit
```
