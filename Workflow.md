# Workflow #

* [Statuses](#statuses)
* [Branches](#branches)
* [Creating own branch](#creating-own-branch)
* [Commits](#commits)
* [Source code](#source-code)
* [Pull requests](#pull-requests)
* [Pull requests: definition of done](#pull-requests-definition-of-done)
* [Code review ticket: definition of done](#code-review-ticket-definition-of-done)
* [Tests: definition of done](#tests-definition-of-done)
* [Merge conflicts](#merge-conflicts)
* [Code review](#code-review)
* [Testing](#testing)
* [Release to staging and production](#release-to-staging-and-production)

---

## Statuses ##

Each task may have such statuses:

1. **Backlog** — new tasks for future releases.
1. **New** — the new task in the current sprint.
1. **Failed Testing** — the task failed testing on any of environments.
1. **Blocked** — the task cannot be developed as it is blocked by another task.
1. **In Progress** — developer is working on task.
1. **Code Review** — developer finished working on task, made pull request, and reviewers are reviewing the source code.
1. **Ready for Deploy on Dev** — code review completed successfully, the task is prepared to be deployed on the development server.
1. **Testing on Dev** — QA is testing the task on the development server.
1. **Ready for Deploy on Staging** — QA tested the task successfully on the development server, the task is prepared to be deployed on the staging server.
1. **Testing on Staging** — QA is testing the task on the staging server.
1. **Ready for Deploy on Production** — QA tested the task successfully on the staging server, the task is prepared to be deployed on the production server.
1. **Testing on Production** — quick testing on the production server.
1. **Completed** — the task is already on live and considered as working properly.
1. **Invalid** — the task with wrong description, or out-of-date task.
1. **Duplicate** — the task that duplicates another task.

The similar statuses are for iOS and Android devices.

![Workflow](images/workflow.png)

---

## Branches ##

We use [Git branching model ↑](http://nvie.com/posts/a-successful-git-branching-model/) by Vincent Driessen, with some modifications.

![Git branching model](images/git-model.png)

There are several main branches automatically deployed on repository update:

`main` — the branch pushed to the production server;

`release-*` — the branch with features and fixes successfully tested on the development server and ready for deployment to the production;

`staging` — the branch pushed to the staging server;

`develop` — the branch pushed to the development server.

**Warning!** `main`, `staging`, `develop` and `release-*` branches should never be rebased as it can make confusions for pull request history and developers already created new branches.

For each new task from the issue tracker a developer creates a **new branch** from latest `release-*` branch (not from `develop`, `staging` or `main`).

If the task is a feature, the branch should be named like:

```
feature/<issue-id>-<feature-name>
```

where

* `<issue-id>` — id of task in the issue tracker;
* `<feature-name>` — short description of task.

Example:

```
feature/SM-618-friendly-urls
```

If the task is a hotfix, the branch should be created from `main` and prefixed with `hotfix/`:

Example:

```
hotfix/SM-639-reg-form-translation-error
```

---

## Creating Own Branch ##

To start work on new functionality, a developer pulls the latest `release-*` branch (to get the latest version of source code). Example:

```
git checkout release-1.4.1
git pull
```
Then developer creates a separate branch for a new function, fix, etc.:
```
git checkout -b feature/name-branch release-1.4.1
```
For example, if there is a task with id SM-610 and title “The button in Danish on the English version”, he may name a branch `feature/SM-610-translate-button`:
```
git checkout -b feature/SM-610-translate-button release-1.4.1
```
Also it is possible to create a branch via Bitbucket/GitHub/GitLab UI.

---

## Commits ##

After developing a feature, developer has to commit it.

Commits are named the similar way:

```
<issue-id> <short description>
```

where

* `<issue-id>` — id of task in the issue tracker (we need it to tie visually to the task);
* `<short description>` — short description of commit.

Examples:

```
SM-675 Fixed registration form validation
```

If we have a large project, we may add module name where changes were made:

```
SM-675 Registration form: fixed form validation
Registration form: fixed form validation SM-675
```

If issue id is prefixed by `#` it is recommended to write issue id at the end of commit message:

```
Registration form: fixed form validation #1234
```

It’s better to use *past tense* than *present tense*. `SM-675 Registration form: fixed form validation` is better than `SM-675 Registration form: fixes form validation`.

Optionally a long description may be added to a commit.

Commits like `Minor fixes` may be accepted if their changes does not affect component or whole system work logics. But it’s better not to use such commit naming.

If commit is related to parent ticket, both sub-ticket and parent ticket IDs should be add to commit message.
For example, if we have story SM-1234 and subticket SM-1240, that commit message may be like below:

```
SM-1234 SM-1240 Registration form: fixed form validation
```

Commit names should not contain words that do not describe direct changes: e. g. “Code review”, “Tech lead said”, “As commented by John”.

**Note:** all names and descriptions are written in English.

Examples of wrong commit messages:

* `SM-1234 Code review: Updated controller to John's comments` — “Code review” term talks about nothing to the reader of the log. Also it says nothing about who John is and what the comment was.
* `SM-1234 Controller update` — Hard to understand what was changed and where.
* `SM-1234 mistake fixes` — Typo? Logics? Content?
* `SM-1234 Registration form: fixes form validation` — It will be harder to make `git rebase` for commits starting with `#`.
* `SM-1234` — It tells absolutely nothing until you open the issue in your issue tracket.
* `SM-1234 spaces fix` — In content? Indentation? UI?
* `minus amount` — Unknown context.
* `Fixed registration form validation` — No issue id — therefore, there will not be any integration with your issue tracker. Also, you’ll not be able to search by issue id.

---

## Source code ##

Each class or method should have [description ↑](http://phpdocu.sourceforge.net/howto.php) and **understandable name**.

Methods should contain no more than **20–35 lines** of code. Its logics of work has to be understandable **without** inline comments (by method names).

Source code has to comply with the [code style](Code-Style).

All **database changes** related to the task have to be included as migrations (with code that makes changes and code that reverts them).

If the code relies on some initial data in DB, this initial data should be included into migrations. All new migrations should include comments for each column, table or procedure. Each migration should contain `up`- and `down`-migrations.

If we rollback migration, the DB scheme and its data should returned to the previous stage.

Each task should have **tests** written by a developer. The tests check whether a component works in the way a developer designed.

Before sending a pull request, make sure that **all available tests passed** (“green”).

---

## Pull Requests ##

Developer pushes changes to the remote repository and creates pull requests of his branch to branches `develop`, `staging` and `main`. Pull request can include several commits, but all these commits should belong to the same task.

Pull request is created with Bitbucket/GitHub/GitLab interface.

Pull request should contain source code solving **one issue task**. No other tasks or commits are allowed to be included. Other tasks should have its own branches and pull requests.

Pull request title consists of **issue id** and short **description** (`SM-675 Registration form: fixed form validation`).

If you have some notes, write them in the pull request description or in comments to the task.

Pull request is sent only when task is **fully completed**. Pull requests of partially completed tasks are not accepted.

If pull request has **merge conflicts** they should be [resolved](#merge-conflicts). Merge conflicts for `develop` should be resolved right after pull request creation. Pull requests for `staging` and `main` should be resolved on tech lead request.

---

## Pull Requests: Definition of Done ##

To be accepted the pull request has to meet such requirements:

* Pull request has correct name. It includes ticket IDs in its title. Example: `SM-675 Registration form: fixed form validation`
* If new information is added to configs, a pull request description should contain information about config changes.
* Also pull request description should contain all information for deployment process if root README.md is not enough.
* If deployment process is changed then root `README.md` is changed accordingly.
* Branch has correct name (short description prefixed by issue id). Example: `feature/SM-639-hotfix-reg-form-translation-error`
* All commits are named correctly — have proper description and issue id. Examples: `SM-675 Fixed registration form validation` (ID — first, then description; if issue id is not prefixed by `#`) or `Fixed registration form validation #675` (description — first, then ID; if issue id is prefixed by `#`).
* Pull request does not have commits not related to the task.
* Pull request does not have merge conflicts.
* Unit tests (for classes) and functional tests (for API and frontend) are included. For story tickets acceptance tests may be added. All test should work isolated and independently, and cover all new functionality.
* All new functionality is properly logged.
* PHPDoc and JSDoc are added to all methods changed. Each method and class should have proper description — with each param or property specified by type, param name and its description.
* Each changed method/class/property should be with PHPDoc or JSDoc. Even if the change is minor.
* All new changes should comply to the specified code style.
* All pipelines/tests are passed (“green”).
* Pull request means that the ticket is completed.
* Pull request has fixes for all comments if the previous pull request has been declined.
* Before creating pull request the task should be properly updated. See the section [below](#code-review-ticket-definition-of-done).


---

## Code Review Ticket: Definition of Done ##

Before setting ticket to status “Code review” and creating a pull request, this ticket should meet such requirements:

* All documentation and wiki should be updated (including design layouts, API endpoints, scenarios of work).
* If the ticket task is related to UI changes, then 1) the design layouts (or link to them) should be included into this ticket; 2) screenshots of result should be added as comments to ticket; 3) design layouts should be uploaded to wiki.
* If API endpoint is updated, the link should be added to the ticket as comment.
* Pull request is created on Bitbucket/GitHub/GitLab for the `develop` branch. If it is a hotfix, PRs should be created for all main branches.
* All subtickets of this ticket is done.
* Ticket status is set to “Code review”.

---

## Tests: Definition of Done ##

**Unit tests:**

* All new or modified classes are covered by tests.
* All needed fixtures are added.
* Classes are tested as isolated: mocks are used, external resources are not used, etc.

**API:**

* Check how endpoint work with correct authentication.
* Check how endpoint work with incorrect authentication.
* Check how endpoint work without authentication.
* Check whether good response is returned in correct format (e. g. JSON).
* Check whether good response has correct response codes (200, 201, 204, etc).
* Check whether error response is returned in correct format (e. g. JSON).
* Check whether error or validation response has correct response codes (400, 401, 422, 502, etc).
* Check whether authenticated user has access only to allowed endpoints, id, sub-endpoints.
* Check whether proper methods are used (GET, POST, PUT, etc).
* Check whether correct information is returned.
* Check whether all properties are returned in correct types.

---

## Merge Conflicts ##

If pull request has a **merge conflict**:

1. developer creates a new branch from the destination one,
2. then he makes a pull request of his branch to that new branch,
3. resolves conflict
4. and creates a new pull request of the resolved branch.

Note that we **do not use fast-forward**. Always add `--no-ff` option.

**Never resolve merge conflicts in the working branch!**

> Example:

> We have destination branch — `develop`. A developer finished working in `feature/SM-610-translate-button`.

> He creates pull request from `feature/SM-610-translate-button` to `develop`.

> If this pull request has a conflict the developer creates a new branch from `develop` and names it like `feature/SM-610-develop-merge`. He creates pull request from `feature/SM-610-translate-button` to `feature/SM-610-develop-merge`.

> Then he resolves the conflict in `feature/SM-610-develop-merge`, makes merging, creates a new pull request from `feature/SM-610-develop-merge` to `develop`. This pull request will not have a conflict. Then tech lead merges these branches.

> As result we have clear working branch `feature/SM-610-translate-button` and resolved conflict in `develop`.

```
git checkout feature/SM-610-translate-button
git pull
git checkout develop
git pull
git checkout -b feature/SM-610-develop-merge
git merge --no-ff feature/SM-610-translate-button
```

If developer has a merge conflict he should make changes that are directly related to the conflict. All other fixes (typo, bugs, etc) have to be fixed in a separate commit. So never add new features or fix bugs in a merging branch!

---

## Code Review ##

After creating a pull request the task goes for [code review](Code-Review).

If code review is passed then the tech lead merges the pull request into `develop`.

After this, the task goes to QAs.

---

## Testing ##

QAs test this task. And if everything’s is ok the tech lead merges this branch into `release-*` (if this task has to be deployed this sprint).

If something is not working or a bug is found, the branch is not merged, the corresponding pull requests are declined, and the task is returned to the developer.

---

## Release to Staging and Production ##

At the end of the sprint the tech lead merges `release-*` branch into `staging`.

QAs do testing on the staging server as pre-production version.

If all ticket on the staging server work normally, the tech lead merges `release-*` branch into `main`.
Then he adds a tag with this version on `main`.

QAs do smoke testing on production.

> Example:

> We had branch `release-1.4.1`.

> This means all tickets in `release-1.4.1` were tested on development server.

> Now we are working tickets. When they are complete and tested on development server, we can merge those ticket into `release-1.4.1`.

> We merge `release-1.4.1` into `staging`. QAs test it. If bugs found, the corresponding tickets go back into work. If everything’s ok, we go futher.

> We merge `release-1.4.1` into `main`. This means we have release version 1.4.1. So now we set tag `v1.4.1`.

> Then we create a new branch `release-0.4.2` from `release-1.4.1`. So `release-0.4.2` will be a new base branch for new tickets.

**Note:** Common developers should not merge into `develop`, `staging`, `release-*` or `main` by themselves!
