# Releasing

This page describes the steps for publishing a new Home Assistant release. Those steps requires that you don't use forks but work with the repositories themself. The hass-release script is a helper to do a release.

## Release preparation (3 days before release)

### GitHub

* Merge master into dev to make the PR mergeable.
* Cut a release branch from dev. For example the milestone name.
* Create a pull request from the release branch to master with the upcoming release number as the title.
* Update setup.py with the correct version number and push that commit to release branch.

## Release day

### GitHub

* Cherry-pick the milestoned PRs that need to get into the release.
* Close the milestone.
* Merge pull request (DO NOT SQUASH!). Use Merge pull request.
* Go to releases, click Draft a new release and tag a new release on the master branch. "Tag version" and "Release title" are the version number (O.x for major version, 0.x.y for minor and bug fix releases). Press "Publish release" to finish the process.
* Merge master into dev.
* Update setup.py with the upcoming version number (including the dev tag) and push that commit to the dev branch.

# Bugfix Release

* Checkout master and update it.
* Create a new release branch from master.
* Cherry-pick the PRs which were milestoned.
* Update setup.py with the correct version number and push that commit to release branch.
* Create a pull request from the release branch to master with the upcoming release number as the title.
* Merge pull request (DO NOT SQUASH!). Use Merge pull request.
* Go to releases, click Draft a new release and tag a new release on the master branch. "Tag version" and "Release title" are the version number (O.x for major version, 0.x.y for minor and bug fix releases). Press "Publish release" to finish the process.
