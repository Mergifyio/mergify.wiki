# Getting started

## Installation

First login with your Githup account on https://mergify.io/

Next, go to https://github.com/apps/mergify/installations/new, and enroll repositories where you want mergify.io enabled.

## Configuration

On root of each repository, create a .mergify.yml file with the minimal content to apply the defaults policies:

```
policies:
```

A more realitic example will look like:

```
policies:
  default:
    required_status_checks:
      contexts:
        - continuous-integration/travis-ci
    required_pull_request_reviews:
      required_approving_review_count: 2
  branches:
    stable/.*:
      required_pull_request_reviews:
        required_approving_review_count: 1
```

"default" is the Github branch protection to use on all branches.
You can define a per branch policy in "branches", to match multiple branch at once you can use a regex.

All Github branch protection features are available. You can read more detail on each attributes on: https://developer.github.com/v3/repos/branches/#update-branch-protection

## Default policy configuration
```
required_status_checks:
  strict: True
  contexts:
      - continuous-integration/travis-ci
required_pull_request_reviews:
  dismiss_stale_reviews: true
  require_code_owner_reviews: false
  required_approving_review_count: 1
restrictions: null
enforce_admins: true
```