#SDLC Software development lifecycle

### Tickets 

_Stories_, also known as “User stories” are the requirements written from the end-user perspective and  start with a sentence that describes what we would like to do as the end user of the product.

_Tasks_ define all the related work that has to be done to complete the Story.

### Environments
* Testing: gh-pages (link?)
* Live: TBD (Heroku, Netlify?)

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
* Developer creates PR for feature branch against develop branch. PR should be configured to do a squash commit. PR should leave the source branch so it can be merged later into the release branch, in addition to develop.
* PR must be approved at least by 2 team members and get merged into develop branch by developer
* Developer deploy develop branch for testing
* QAs perform testing

### Testing
After PR approval, code owner move ticket in testing and deploy develop branch to testing environment. Notify testers (optional). Testing your own tasks is forbidden.  

After testing QA move ticket in DONE on success or in PROGRESS on fail with the relevant feedback (what went wrong) in card comments. Breaking change can be rolled back by tester request.