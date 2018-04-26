## Installation

First login with your Githup account on https://mergify.io/

Next, go to https://github.com/apps/mergify/installations/new, and enroll repositories where you want mergify.io enabled.

## Configuration

On root of each repository, create a .mergify.yml file with the minimal content to apply the defaults policies:

```
cd <myrepo>
echo "policies:" > .mergify.yml
git add .mergify.yml
git commit -m "Enable mergify.io"
git push
```

A more realistic example of the .mergify.yml file would look like :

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

`default` is the Github branch protection to use on all branches.

You can define a per branch policy in `branches`, to match multiple branch at once you can use a regex.

All Github branch protection features are available. You can read more detail on each attributes on: https://developer.github.com/v3/repos/branches/#update-branch-protection

## Mergify.io is now ready, what will happen next ?

Now when a contributor will send a Pull Request to this repository, Mergify will post a status check about the state
of this Pull Request.

[[https://raw.githubusercontent.com/wiki/Mergifyio/mergify-engine/mergify-status-ko.png|alt=status check]]

When all criteria of the policies are OK, Mergify will merge the base branch into the PR, wait one last time for the required CI status. And if the Pull Request still pass the CI. Mergify.io will automatically merge your Pull Request.

[[https://raw.githubusercontent.com/wiki/Mergifyio/mergify-engine/mergify-merge.png|alt=merge]]

Mergify.io merge a Pull Request automatically only when this one is up to date and pass your policy criteria.

You can follow the state of the mergify merge queue at https://mergify.io/dashboard

Now, that Mergify.io is setuped, you can go back on what matter for your project and let us babysit your Pull Requests.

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