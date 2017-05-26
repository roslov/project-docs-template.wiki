# Most Used Git Commands #

* [Setup](#setup)
* [Branches](#branches)
* [Commits](#commits)
* [Rebase](#rebase)
* [Revert](#revert)
* [Remove](#remove)
* [Stash](#stash)
* [Merge](#merge)
* [Push](#push)
* [Pull](#pull)
* [Tagging](#tagging)
* [History](#history)
* [.gitignore and .gitkeep](#gitignore-and-gitkeep)

Here we gathered the commands that may be useful to you.

Also you can read good article about [how to work with Git ↑](https://www.atlassian.com/git/tutorials/comparing-workflows).

---

## Setup ##

Checkout repo from Bitbucket:

```
git clone git@bitbucket.org:teamname/repo-name.git [-b branch-name]
```

or

```
git clone https://username@bitbucket.org/teamname/repo-name.git [-b branch-name]
```

Set username and email locally:

```
git config user.name "John Doe"
git config user.email johndoe@example.com
```

Set username and email globally:

```
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
```

---

## Branches ##

Create branch and switch to it:

```
git checkout -b branch-name
```

Browse branches:

```
git branch
```

Fetch remote branches:

```
git fetch
```

Switch branch:

```
git checkout branch-name
```

Delete a local branch:

```
git branch -d local-branch-name
```

---

## Commits ##

Add a file to next commit:

```
git add path/to/file
```

Commit to local branch:

```
git commit -m "commit message"
```

*Note: To link the commit to the right Jira ticket, specify the ticket key in the commit message.*

---

## Rebase ##

[How to edit an incorrect commit message in Git? ↑](http://stackoverflow.com/questions/179123/edit-an-incorrect-commit-message-in-git)

[How to modify a specified commit in git? ↑](http://stackoverflow.com/questions/1186535/how-to-modify-a-specified-commit-in-git)

[How to undo the last commit? ↑](http://stackoverflow.com/questions/927358/how-do-you-undo-the-last-commit)

---

## Revert ##

Revert local change to a file:

```
git checkout -- filename
```

---

## Remove ##

Remove a file:

```
git rm path/to/file
```

Remove a file from repo but not locally:

```
git rm --cached path/to/file
```

Remove a folder:

```
git rm -rf path/to/folder
```

Remove a folder from repo but not locally:

```
git rm -rf --cached path/to/folder
```

---

## Stash ##

Stash current changes to clean up the working directory so that they can be applied again later:

```
git stash
```

View stashed list:

```
git stash list
```

Apply one of previous stash:

```
git stash apply [stash@{#}]
```

Clear all stashes at once:

```
git stash clear
```

[More details about stashing ↑](http://git-scm.com/book/en/v1/Git-Tools-Stashing)

---

## Merge ##

Merge other branch into yours:

```
git checkout your-branch
git merge --no-ff other-branch
```

*Note: Make sure other-branch is already fetched into local repo.*

---

## Push ##

Push to remote branch:

```
git push remote-name branch-name
```

---

## Pull ##

Pull updates from remote branch:

```
git checkout branch-name
git pull
```

---

## Tagging ##

List existing tags:

```
git tag
```

Show a particular tag:

```
git show 0.5.1
```

Create a new tag:

```
git tag -a v0.5.3 -m '20141001 release'
```

Share tags:

```
git push origin --tags
```

Remove a tag:

```
git tag -d tag-name
git push origin :refs/tags/tag-name
```

Check out a tag:

```
git checkout -b version2 v2.0.0
```

---

## History ##

View commit history:

```
git log --pretty=format:"%h %s" --graph
```

View a selected commit message:

```
git log --format=%B -n 1 <commit>
```

[Viewing the commit history ↑](http://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History)

---

## .gitignore and .gitkeep ##

You can use `.gitignore` file to skip files that you don’t want to commit into repo. This file must be saved and committed to the repo.

```
# Ignore vendor folder
vendor/

# Ignore all text files
*.txt
```

Ignore all files in a folder:

```
*
!.gitignore
```

If you want to keep an empty folder in repo, create an empty `.gitkeep` file in that folder.