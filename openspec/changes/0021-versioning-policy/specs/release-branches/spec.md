## Purpose

Where a fix or a minor of an older major is released. One long-lived branch for the major gives it a place, and the version-line rule keeps the branch and the main branch from releasing the same version.

## ADDED Requirements

### Requirement: An older major is released from one branch

In every in-scope repository, a major that the main branch no longer releases SHALL be released from one branch named `v<major>`. The branch SHALL release patches and minors of that major only. It SHALL change only through a pull request and SHALL never be deleted or force-pushed.

#### Scenario: A fix for the older major

- **WHEN** the main branch works on major 2 and a fix is needed for major 1
- **THEN** the fix is released as a version of major 1 from the branch `v1`

#### Scenario: A breaking change on the branch

- **WHEN** a commit marked breaking lands on the branch of a major
- **THEN** the branch releases no version of the next major

### Requirement: Main and a branch never release one version

Once the branch of a major exists, the main branch's release path SHALL refuse any version of that major. The refusal SHALL come before the tag is made.

#### Scenario: A fix on main after the cut

- **WHEN** the branch `v1` exists and a fix on the main branch would release a version of major 1
- **THEN** the main branch's release path refuses it, and no tag is made

#### Scenario: The first breaking change on main

- **WHEN** the branch `v1` exists and a breaking change lands on the main branch
- **THEN** the main branch releases a version of major 2

### Requirement: A branch is protected before it can release

The branch of a major SHALL have the same protection as the main branch before a release workflow that runs on it can read the release key. A pull request into the branch SHALL run the same required checks as a pull request into the main branch.

#### Scenario: A backport pull request

- **WHEN** a pull request targets the branch of a major
- **THEN** the same required checks run as for the main branch
