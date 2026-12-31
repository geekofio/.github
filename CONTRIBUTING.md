# Contributing to geekofio

## Sign-off

Every commit carries a sign-off line certifying the [Developer Certificate of Origin](https://developercertificate.org/). Add it with `git commit -s`. Contributions are licensed under the license of the repository they go into, and nobody is asked to assign copyright.

## Pull requests

Titles follow [Conventional Commits](https://www.conventionalcommits.org/), for example `fix: refuse actions when the lease has lapsed`. Pull requests are squash-merged, so the title becomes the commit.

A change to the platform that affects what agents may do comes with a test that tries to break the rule it touches.

## Repository settings

`settings/expected.json` records the branch rules on the public repositories. After changing a ruleset or a default branch, or adding, removing, archiving or unarchiving a public repository, update that file in a pull request. The `settings` workflow fails while the two differ.

## Charter changes

A change to the charter follows the amendment process in section 3.8 of the charter, waiting periods included. Layers 1 and 2 are shared by every instance and change slowest.
