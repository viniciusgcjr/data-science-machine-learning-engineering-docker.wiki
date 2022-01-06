Welcome to the data-science-machine-learning-engineering-docker wiki!

# Development

We must use Using Gitflow

* https://nvie.com/posts/a-successful-git-branching-model/

## Branches

* `master`: production-grade
* `develop`: everything `WIP`
* `feature/*`: everything new being added
* `bugfix/*`: anything broken in the branch `develop`
  * Send PR against `develop`
* `hotfix/*`: anything broken in the branch `master`
  * Send PR against `master`
* `release/*`: Releases for production
  * Send PR from `develop -> master`