# Git Branch Strategy

We use the well known [GitLab Flow][gitlab-flow] as branching and merching strategy.
This means:

- our main branch is always "production ready"
- we don't push directly into main
- we use feature branches for bugfix and feature development
- for releases we use release branches. The naming is `releases/v<Major.Minor>`
  - release will be tagged with `v<Major.Minor>.0`
  - release update will be tagged with `v<Major.Minor.UpdateNumber>`
  - no Rebase or Squash merges into release branches

For more details read the [GitLab Flow Best Practices][gitlab-flow-practices], please.

[gitlab-flow]: https://about.gitlab.com/topics/version-control/what-is-gitlab-flow/
[gitlab-flow-practices]: https://about.gitlab.com/topics/version-control/what-are-gitlab-flow-best-practices/
