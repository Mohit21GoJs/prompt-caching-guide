# Glossary

This glossary defines common terms that teams use when they plan, build, test, and release software.

## Acceptance test

An acceptance test checks whether a change does what the people who asked for it need, and it is usually written from the user's point of view. Teams often agree on these checks before the work starts so that everyone shares the same definition of done. Passing them is a common condition for a change to move on toward release.

## Artifact

An artifact is any file produced by a build, such as a compiled binary, a container image, or a package. Artifacts are stored in a registry or repository so that the same exact file can be tested and then deployed. Keeping one immutable artifact per version makes releases easier to trace and to repeat.

## Backlog

A backlog is an ordered list of work that a team has not yet started, including features, fixes, and chores. Items at the top are usually the most valuable or the most urgent, and the list is reviewed and reordered regularly. A healthy backlog reflects current priorities and removes items that no longer matter.

## Blue-green deployment

A blue-green deployment runs two identical production environments, where only one of them, the live one, serves real traffic at any moment. The new version is deployed to the idle environment and tested there before the router switches traffic over to it. If something goes wrong, switching the router back restores the previous version within seconds.

## Branching strategy

A branching strategy is the set of rules a team follows for creating, naming, merging, and deleting branches in version control. It answers questions such as how long a branch may live, who may merge to the main line, and how releases are cut. Choosing a strategy is a trade-off between isolation for developers and the cost of merging later.

## Build pipeline

A build pipeline is an automated sequence of steps that turns source code into a tested, deployable artifact. Typical steps include fetching dependencies, compiling, running tests, and running static checks. The pipeline runs on every change so that problems are found close to the moment they were introduced.

## Canary release

A canary release sends a small share of real traffic to a new version while most users stay on the current one. The team watches error rates, latency, and business measures for the canary group before increasing its share step by step. If the metrics degrade, the canary is removed and only a small number of users were affected.

## Change failure rate

Change failure rate is the share of deployments to production that cause a failure needing a fix, a rollback, or a hotfix. It is one of the four key measures of software delivery performance popularized by the DORA research. A low rate suggests that changes are small, well tested, and released with safe practices.

## Chaos engineering

Chaos engineering is the practice of deliberately injecting failures, such as a stopped server or a slow network, into a system to see how it behaves. The goal is to find weaknesses before they cause a real outage. Experiments are planned, limited in scope, and stopped quickly if the impact becomes too large.

## Code review

Code review is the practice of having another person read a change before it is merged into the main code. Reviewers look for defects, unclear design, missing tests, and risks that the author may have missed. The review also spreads knowledge of the codebase across the team.

## Container

A container packages an application together with the libraries and settings it needs so that it runs the same way on any host. Containers share the host operating system kernel, which makes them lighter than full virtual machines. They are often used as the deployable artifact in modern build pipelines.

## Continuous delivery

Continuous delivery is the practice of keeping software in a state where it can be released to production at any time with a manual decision. Every change passes through an automated pipeline that builds, tests, and prepares it for release. The final step to production is a deliberate choice rather than an automatic one.

## Continuous deployment

Continuous deployment goes one step beyond continuous delivery by releasing every change that passes the pipeline straight to production. No human approval is needed for each release, so the quality of the automated checks becomes critical. Teams using it usually depend on small changes, feature flags, and fast rollbacks.

## Continuous integration

Continuous integration is the practice of merging developers' changes into a shared main line frequently, often several times a day. Each merge triggers an automated build and test run so that conflicts and breakages are caught early. The practice keeps the shared code close to a working state at all times.

## Dark launch

A dark launch deploys a new feature to production and runs it in the background without showing the result to users. The team can observe real load, performance, and errors while the feature remains invisible to customers. When the behavior looks correct, the feature is exposed gradually.

## Dependency management

Dependency management is the process of declaring, pinning, updating, and auditing the external libraries a project relies on. Lock files record the exact versions that were tested so that builds are reproducible. Keeping dependencies current also reduces the risk of known security vulnerabilities.

## Deployment frequency

Deployment frequency measures how often a team releases changes to production. It is one of the four key measures of software delivery performance, and high-performing teams often deploy on demand, many times a day. Frequent small deployments tend to carry less risk than rare large ones.

## Feature flag

A feature flag is a switch in code or configuration that turns a feature on or off without a new deployment. Flags allow teams to merge unfinished work safely, test in production with selected users, and disable a problem quickly. Old flags should be removed once a feature is settled, because unused flags add complexity.

## Hotfix

A hotfix is a small, urgent change made directly to a production version to repair a serious problem. It usually bypasses the normal planning queue and is released as soon as it passes a focused set of tests. After a hotfix, the same fix must also be merged back into the main line so that it is not lost in the next release.

## Immutable infrastructure

Immutable infrastructure is an approach where servers or containers are never changed after they are created. When a change is needed, a new instance is built from an updated definition and the old one is replaced. This removes configuration drift and makes every environment easier to reproduce.

## Infrastructure as code

Infrastructure as code is the practice of defining servers, networks, and other resources in version-controlled files instead of configuring them by hand. The files can be reviewed, tested, and applied repeatedly to produce the same environment. This makes infrastructure changes traceable and easier to recover after a failure.

## Integration test

An integration test checks that several components work together correctly, such as a service and its database or two services talking over a network. These tests are slower and more complex than unit tests, but they catch problems at the boundaries between parts. Teams usually keep them focused on key interactions to limit maintenance cost.

## Lead time for changes

Lead time for changes is the time from when a change is committed to when it is running in production. It is one of the four key measures of software delivery performance and shows how quickly value reaches users. Long lead times often point to manual approvals, slow tests, or large batches of work.

## Mean time to recovery

Mean time to recovery, often called MTTR, is the average time it takes to restore service after a failure in production. It is one of the four key measures of software delivery performance and reflects how well a team detects, responds to, and fixes incidents. Fast rollbacks, good monitoring, and clear runbooks all shorten it.

## Merge conflict

A merge conflict happens when two branches change the same lines of a file in different ways and version control cannot combine them automatically. The developer must read both versions and decide which result is correct. Frequent small merges reduce the size and frequency of conflicts.

## Monorepo

A monorepo is a single version control repository that holds the code for many projects or services. It makes it easier to share code, make coordinated changes across projects, and apply one set of tooling. It also requires good build tooling so that only the affected parts are built and tested.

## Observability

Observability is the ability to understand what a running system is doing by examining the data it produces. The main data types are logs, metrics, and traces, and together they let engineers ask new questions without changing the code. Good observability shortens the time needed to diagnose unexpected behavior in production.

## Post-mortem

A post-mortem is a written review of an incident that describes what happened, why it happened, and how the team responded. It focuses on systems and processes rather than blaming individuals. The document ends with concrete follow-up actions that aim to prevent a repeat.

## Pull request

A pull request is a proposal to merge a branch of changes into another branch, together with a place for discussion and review. It shows the diff, allows reviewers to comment on specific lines, and usually runs automated checks before merging. Many teams use pull requests as the main gate for code review.

## Regression testing

Regression testing re-runs existing tests after a change to confirm that previously working behavior still works. It protects against changes that fix one problem but quietly break another. Most teams automate regression tests so they run on every change in the build pipeline.

## Release candidate

A release candidate is a build that is considered ready for release unless serious problems are found during final testing. It is usually built from the same code that will be shipped and is tested in an environment close to production. If no blocking issues appear, the same candidate is promoted to the final release.

## Rollback

A rollback returns a system to a previous, known good version after a faulty release. Rolling back is often the fastest way to restore service, and it is safest when the previous artifact is still available and the database changes are backward compatible. Teams practice rollbacks so they can perform them calmly during an incident.

## Semantic versioning

Semantic versioning is a numbering scheme of the form major, minor, and patch, where each part signals the kind of change. A major change breaks existing users, a minor change adds compatible features, and a patch change fixes bugs without altering behavior. The scheme lets consumers decide how safely they can upgrade a dependency.

## Service level objective

A service level objective is a target for a measurable aspect of a service, such as the share of requests that succeed within a given time. It turns a vague goal of reliability into a number that the team can track. When the objective is at risk, the team often slows feature work to focus on stability.

## Smoke test

A smoke test is a small, quick set of checks that confirms the most important functions of a system work after a build or deployment. It answers whether the software is fundamentally healthy before deeper testing begins. A failed smoke test usually stops the release immediately.

## Staging environment

A staging environment is a production-like setup used to test a release before real users see it. It should match production in configuration, data shape, and infrastructure as closely as practical. Problems found in staging are cheaper to fix than problems found after release.

## Technical debt

Technical debt is the future cost created when the team chooses a quick or simple solution now instead of a better one that would take longer. Like financial debt, it can be useful when used deliberately, but it accrues interest as the code becomes harder to change. Teams manage it by tracking known shortcuts and scheduling time to repay them.

## Trunk-based development

Trunk-based development is a practice where developers integrate small changes into a single main branch, called the trunk, at least once a day. Long-lived feature branches are avoided, and unfinished work is hidden behind feature flags. The approach keeps merges small and supports continuous integration.

## Unit test

A unit test checks one small piece of code, such as a function or a class, in isolation from the rest of the system. Unit tests are fast and cheap to run, so developers can run them constantly while they work. A good suite of them gives quick feedback when a change breaks the logic of a component.

## Version control

Version control is a system that records every change made to files over time, so that any earlier state can be restored and compared. It lets several people work on the same project, keeps a history of who changed what and why, and supports branching and merging. Git is the most widely used version control system today.
