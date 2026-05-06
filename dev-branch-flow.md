# Git Branching Strategy

We follow the [GitLab Flow][gitlab-flow] as our standard branching and merging strategy.

## Core Principles

- The **main** branch is always "production ready."
- No direct pushes to **main**.
- Use **feature branches** for all bug fixes and feature development.
- Use **release branches** for production releases.
  - Naming convention: `releases/v<Major.Minor>`
  - Initial releases are tagged: `v<Major.Minor>.0`
  - Subsequent updates are tagged: `v<Major.Minor.Patch>`
  - **No** Rebase or Squash merges into release branches to maintain a clean history.

For further details, please refer to the [GitLab Flow Best Practices][gitlab-flow-practices].

---

## Building Release Candidates

1. Create a new release branch from `main`: `releases/v<Major.Minor>`
2. Verify the version in the `.version` file.
3. Tag the version:
   `git tag v<Major.Minor.Patch>-rc<No> -m "Version <Major.Minor.Patch>-rc<No>"`
4. Push the tag to remote:
   `git push --tags`

> **Note:** Pushing a tag triggers a GitHub Workflow. This workflow builds the proxy as a Docker container and a Home Assistant app, signs both, and automatically creates a Pull Request to update the [Home Assistant repository][ha_repro].

---

## Building a Final Release

1. Update the **Changelog** and merge the changes into both `main` and the respective `release` branch.
2. Verify the version in the `.version` file and ensure it is synced across `main` and the `release` branch.
3. Switch to the release branch: `git checkout releases/v<Major.Minor>`
4. Tag the final version:
   `git tag v<Major.Minor.Patch>-rel -m "Version <Major.Minor.Patch>-rel"`
5. Push the tag to remote:
   `git push --tags`

> **Note:** Pushing a tag triggers a GitHub Workflow. This workflow builds the proxy as a Docker container and a Home Assistant app, signs both, and automatically creates a Pull Request to update the [Home Assistant repository][ha_repro].

[gitlab-flow]: https://about.gitlab.com/topics/version-control/what-is-gitlab-flow/
[gitlab-flow-practices]: https://about.gitlab.com/topics/version-control/what-are-gitlab-flow-best-practices/
[ha_repro]:https://github.com/s-allius/ha-addons
