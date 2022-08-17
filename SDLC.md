#SDLC Software development lifecycle

### Tickets 

_Stories_, also known as “User stories” are the requirements written from the end-user perspective and  start with a sentence that describes what we would like to do as the end user of the product.

_Tasks_ define all the related work that has to be done to complete the Story.

### Gitlab flow
https://docs.gitlab.com/ee/topics/gitlab_flow.html

### Branch naming convention:
* feature 
* bug
* hotfix (optional)
* release (optional)

No other names allowed, sample: `feature/RSL-1111-add-auth-page`

### Commit naming convention
Al commits should be prefixed with the issue number
`RSL-1111: My commit message`

### Branching workflow 

* For each feature/bug in the sprint, a Developer creates branch from develop branch
* Developer works on feature
* Developer completes a feature
* Developer creates MR for feature branch against develop branch. MR should be configured to do a squash commit. MR should leave the source branch so it can be merged later into the release branch, in addition to develop.
* MR is approved at least by 2 team members get merged into develop branch by developer
* Develop deploy develop branch for testing
* QAs perform testing