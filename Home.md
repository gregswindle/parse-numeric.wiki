## <img alt="Terminal" height="60" width="60" valign="bottom" src="https://git-scm.com/images/logos/downloads/Git-Icon-1788C.png"> git-tips

> ![Terminal][octicon-terminal] A collection of quick Git CLI/Terminal commands, tested on `git version 2.7.4 (Apple Git-66)`.

## Table of contents

<!-- @doxie.inject start toc -->
<!-- Don’t remove or change the comment above – that can break automatic updates. -->
1. [Everyday Git in twenty commands or so](#1-everyday-git-in-twenty-commands-or-so)
1. [Show helpful guides that come with Git](#2-show-helpful-guides-that-come-with-git)
1. [Search change by content](#3-search-change-by-content)
1. [Remove sensitive data from history, after a push](#4-remove-sensitive-data-from-history-after-a-push)
1. [Sync with remote, overwrite local changes](#5-sync-with-remote-overwrite-local-changes)
1. [List of all files till a commit](#6-list-of-all-files-till-a-commit)
1. [Git reset first commit](#7-git-reset-first-commit)
1. [List all the conflicted files](#8-list-all-the-conflicted-files)
1. [List of all files changed in a commit](#9-list-of-all-files-changed-in-a-commit)
1. [Unstaged changes since last commit](#10-unstaged-changes-since-last-commit)
1. [Changes staged for commit](#11-changes-staged-for-commit)
1. [Show both staged and unstaged changes](#12-show-both-staged-and-unstaged-changes)
1. [List all branches that are already merged into master](#13-list-all-branches-that-are-already-merged-into-master)
1. [Quickly switch to the previous branch](#14-quickly-switch-to-the-previous-branch)
1. [Remove branches that have already been merged with master](#15-remove-branches-that-have-already-been-merged-with-master)
1. [List all branches and their upstreams, as well as last commit on branch](#16-list-all-branches-and-their-upstreams-as-well-as-last-commit-on-branch)
1. [Track upstream branch](#17-track-upstream-branch)
1. [Delete local branch](#18-delete-local-branch)
1. [Delete remote branch](#19-delete-remote-branch)
1. [Delete local tag](#20-delete-local-tag)
1. [Delete remote tag](#21-delete-remote-tag)
1. [Undo local changes with the last content in head](#22-undo-local-changes-with-the-last-content-in-head)
1. [Revert: Undo a commit by creating a new commit](#23-revert-undo-a-commit-by-creating-a-new-commit)
1. [Reset: Discard commits, advised for private branch](#24-reset-discard-commits-advised-for-private-branch)
1. [Reword the previous commit message](#25-reword-the-previous-commit-message)
1. [See commit history for just the current branch](#26-see-commit-history-for-just-the-current-branch)
1. [Amend author.](#27-amend-author)
1. [Reset author, after author has been changed in the global config.](#28-reset-author-after-author-has-been-changed-in-the-global-config)
1. [Changing a remote's URL](#29-changing-a-remotes-url)
1. [Get list of all remote references](#30-get-list-of-all-remote-references)
1. [Get list of all local and remote branches](#31-get-list-of-all-local-and-remote-branches)
1. [Get only remote branches](#32-get-only-remote-branches)
1. [Stage parts of a changed file, instead of the entire file](#33-stage-parts-of-a-changed-file-instead-of-the-entire-file)
1. [Get git bash completion](#34-get-git-bash-completion)
1. [What changed since two weeks?](#35-what-changed-since-two-weeks)
1. [See all commits made since forking from master](#36-see-all-commits-made-since-forking-from-master)
1. [Pick commits across branches using cherry-pick](#37-pick-commits-across-branches-using-cherry-pick)
1. [Find out branches containing commit-hash](#38-find-out-branches-containing-commit-hash)
1. [Git Aliases](#39-git-aliases)
1. [Saving current state of tracked files without commiting](#40-saving-current-state-of-tracked-files-without-commiting)
1. [Saving current state of unstaged changes to tracked files](#41-saving-current-state-of-unstaged-changes-to-tracked-files)
1. [Saving current state including untracked files](#42-saving-current-state-including-untracked-files)
1. [Saving current state with message](#43-saving-current-state-with-message)
1. [Saving current state of all files (ignored, untracked, and tracked)](#44-saving-current-state-of-all-files-ignored-untracked-and-tracked)
1. [Show list of all saved stashes](#45-show-list-of-all-saved-stashes)
1. [Apply any stash without deleting from the stashed list](#46-apply-any-stash-without-deleting-from-the-stashed-list)
1. [Apply last stashed state and delete it from stashed list](#47-apply-last-stashed-state-and-delete-it-from-stashed-list)
1. [Delete all stored stashes](#48-delete-all-stored-stashes)
1. [Grab a single file from a stash](#49-grab-a-single-file-from-a-stash)
1. [Show all tracked files](#50-show-all-tracked-files)
1. [Show all untracked files](#51-show-all-untracked-files)
1. [Show all ignored files](#52-show-all-ignored-files)
1. [Create new working tree from a repository (git 2.5)](#53-create-new-working-tree-from-a-repository-git-25)
1. [Create new working tree from HEAD state](#54-create-new-working-tree-from-head-state)
1. [Untrack files without deleting](#55-untrack-files-without-deleting)
1. [Before deleting untracked files/directory, do a dry run to get the list of these files/directories](#56-before-deleting-untracked-filesdirectory-do-a-dry-run-to-get-the-list-of-these-filesdirectories)
1. [Forcefully remove untracked files](#57-forcefully-remove-untracked-files)
1. [Forcefully remove untracked directory](#58-forcefully-remove-untracked-directory)
1. [Update all the submodules](#59-update-all-the-submodules)
1. [Show all commits in the current branch yet to be merged to master](#60-show-all-commits-in-the-current-branch-yet-to-be-merged-to-master)
1. [Rename a branch](#61-rename-a-branch)
1. [Rebases 'feature' to 'master' and merges it in to master ](#62-rebases-feature-to-master-and-merges-it-in-to-master)
1. [Archive the `master` branch](#63-archive-the-master-branch)
1. [Modify previous commit without modifying the commit message](#64-modify-previous-commit-without-modifying-the-commit-message)
1. [Prunes references to remote branches that have been deleted in the remote.](#65-prunes-references-to-remote-branches-that-have-been-deleted-in-the-remote)
1. [Retrieve the commit hash of the initial revision.](#66-retrieve-the-commit-hash-of-the-initial-revision)
1. [Visualize the version tree.](#67-visualize-the-version-tree)
1. [Visualize the tree including commits that are only referenced from reflogs](#68-visualize-the-tree-including-commits-that-are-only-referenced-from-reflogs)
1. [Deploying git tracked subfolder to gh-pages](#69-deploying-git-tracked-subfolder-to-gh-pages)
1. [Adding a project to repo using subtree](#70-adding-a-project-to-repo-using-subtree)
1. [Get latest changes in your repo for a linked project using subtree](#71-get-latest-changes-in-your-repo-for-a-linked-project-using-subtree)
1. [Export a branch with history to a file.](#72-export-a-branch-with-history-to-a-file)
1. [Import from a bundle](#73-import-from-a-bundle)
1. [Get the name of current branch.](#74-get-the-name-of-current-branch)
1. [Ignore one file on commit (e.g. Changelog).](#75-ignore-one-file-on-commit-eg-changelog)
1. [Stash changes before rebasing](#76-stash-changes-before-rebasing)
1. [Fetch pull request by ID to a local branch](#77-fetch-pull-request-by-id-to-a-local-branch)
1. [Show the most recent tag on the current branch.](#78-show-the-most-recent-tag-on-the-current-branch)
1. [Show inline word diff.](#79-show-inline-word-diff)
1. [Show changes using common diff tools.](#80-show-changes-using-common-diff-tools)
1. [Don’t consider changes for tracked file.](#81-dont-consider-changes-for-tracked-file)
1. [Undo assume-unchanged.](#82-undo-assume-unchanged)
1. [Clean the files from `.gitignore`.](#83-clean-the-files-from-gitignore)
1. [Restore deleted file.](#84-restore-deleted-file)
1. [Restore file to a specific commit-hash](#85-restore-file-to-a-specific-commit-hash)
1. [Always rebase instead of merge on pull.](#86-always-rebase-instead-of-merge-on-pull)
1. [List all the alias and configs.](#87-list-all-the-alias-and-configs)
1. [Make git case sensitive.](#88-make-git-case-sensitive)
1. [Add custom editors.](#89-add-custom-editors)
1. [Auto correct typos.](#90-auto-correct-typos)
1. [Check if the change was a part of a release.](#91-check-if-the-change-was-a-part-of-a-release)
1. [Dry run. (any command that supports dry-run flag should do.)](#92-dry-run-any-command-that-supports-dry-run-flag-should-do)
1. [Marks your commit as a fix of a previous commit.](#93-marks-your-commit-as-a-fix-of-a-previous-commit)
1. [Squash fixup commits normal commits.](#94-squash-fixup-commits-normal-commits)
1. [Skip staging area during commit.](#95-skip-staging-area-during-commit)
1. [Interactive staging.](#96-interactive-staging)
1. [List ignored files.](#97-list-ignored-files)
1. [Status of ignored files.](#98-status-of-ignored-files)
1. [Commits in Branch1 that are not in Branch2](#99-commits-in-branch1-that-are-not-in-branch2)
1. [List n last commits](#100-list-n-last-commits)
1. [Reuse recorded resolution, record and reuse previous conflicts resolutions.](#101-reuse-recorded-resolution-record-and-reuse-previous-conflicts-resolutions)
1. [Open all conflicted files in an editor.](#102-open-all-conflicted-files-in-an-editor)
1. [Count unpacked number of objects and their disk consumption.](#103-count-unpacked-number-of-objects-and-their-disk-consumption)
1. [Prune all unreachable objects from the object database.](#104-prune-all-unreachable-objects-from-the-object-database)
1. [Instantly browse your working repository in gitweb.](#105-instantly-browse-your-working-repository-in-gitweb)
1. [View the GPG signatures in the commit log](#106-view-the-gpg-signatures-in-the-commit-log)
1. [Remove entry in the global config.](#107-remove-entry-in-the-global-config)
1. [Checkout a new branch without any history](#108-checkout-a-new-branch-without-any-history)
1. [Extract file from another branch.](#109-extract-file-from-another-branch)
1. [List only the root and merge commits.](#110-list-only-the-root-and-merge-commits)
1. [Change previous two commits with an interactive rebase.](#111-change-previous-two-commits-with-an-interactive-rebase)
1. [List all branch is WIP](#112-list-all-branch-is-wip)
1. [Find guilty with binary search](#113-find-guilty-with-binary-search)
1. [Bypass pre-commit and commit-msg githooks](#114-bypass-pre-commit-and-commit-msg-githooks)
1. [List commits and changes to a specific file (even through renaming)](#115-list-commits-and-changes-to-a-specific-file-even-through-renaming)
1. [Clone a single branch](#116-clone-a-single-branch)
1. [Create and switch new branch](#117-create-and-switch-new-branch)
1. [Ignore file mode changes on commits](#118-ignore-file-mode-changes-on-commits)
1. [Turn off git colored terminal output](#119-turn-off-git-colored-terminal-output)
1. [Specific color settings](#120-specific-color-settings)
1. [Show all local branches ordered by recent commits](#121-show-all-local-branches-ordered-by-recent-commits)
1. [Find lines matching the pattern (regex or string) in tracked files](#122-find-lines-matching-the-pattern-regex-or-string-in-tracked-files)
1. [Clone a shallow copy of a repository](#123-clone-a-shallow-copy-of-a-repository)
1. [Search Commit log across all branches for given text](#124-search-commit-log-across-all-branches-for-given-text)
1. [Get first commit in a branch (from master)](#125-get-first-commit-in-a-branch-from-master)
1. [Unstaging Staged file](#126-unstaging-staged-file)
1. [Force push to Remote Repository](#127-force-push-to-remote-repository)
1. [Adding Remote name](#128-adding-remote-name)
1. [Show the author, time and last revision made to each line of a given file](#129-show-the-author-time-and-last-revision-made-to-each-line-of-a-given-file)
1. [Group commits by authors and title](#130-group-commits-by-authors-and-title)
1. [Forced push but still ensure you don't overwrite other's work](#131-forced-push-but-still-ensure-you-dont-overwrite-others-work)
1. [Show how many lines does an author contribute](#132-show-how-many-lines-does-an-author-contribute)
1. [Revert: Reverting an entire merge](#133-revert-reverting-an-entire-merge)
1. [Number of commits in a branch](#134-number-of-commits-in-a-branch)
1. [Alias: git undo](#135-alias-git-undo)
1. [Add object notes](#136-add-object-notes)
1. [Show all the git-notes](#137-show-all-the-git-notes)
1. [Apply commit from another repository](#138-apply-commit-from-another-repository)
1. [Specific fetch reference](#139-specific-fetch-reference)
1. [Find common ancestor of two branches](#140-find-common-ancestor-of-two-branches)
1. [List unpushed git commits](#141-list-unpushed-git-commits)
1. [Add everything, but whitespace changes](#142-add-everything-but-whitespace-changes)
1. [Edit [local/global] git config](#143-edit-localglobal-git-config)
1. [blame on certain range](#144-blame-on-certain-range)
1. [Show a Git logical variable.](#145-show-a-git-logical-variable)
1. [Preformatted patch file.](#146-preformatted-patch-file)
1. [Get the repo name.](#147-get-the-repo-name)
1. [logs between date range](#148-logs-between-date-range)
1. [Exclude author from logs](#149-exclude-author-from-logs)
1. [Generates a summary of pending changes](#150-generates-a-summary-of-pending-changes)
1. [List references in a remote repository](#151-list-references-in-a-remote-repository)
1. [Backup untracked files.](#152-backup-untracked-files)
1. [List all git aliases](#153-list-all-git-aliases)
1. [Show git status short](#154-show-git-status-short)
1. [Checkout a commit prior to a day ago](#155-checkout-a-commit-prior-to-a-day-ago)
1. [Push a new local branch to remote repository and track](#156-push-a-new-local-branch-to-remote-repository-and-track)
1. [Change a branch base](#157-change-a-branch-base)
1. [Use SSH instead of HTTPs for remotes](#158-use-ssh-instead-of-https-for-remotes)

<!-- Don’t remove or change the comment below – that can break automatic updates. More info at <http://npm.im/doxie.inject>. -->
<!-- @doxie.inject end toc -->


<!-- @doxie.inject start -->
<!-- Don’t remove or change the comment above – that can break automatic updates. -->
## 1. Everyday Git in twenty commands or so

```sh
git help everyday
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 2. Show helpful guides that come with Git

```sh
git help -g
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 3. Search change by content

```sh
git log -S'<a term in the source>'
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 4. Remove sensitive data from history, after a push

```sh
git filter-branch --force --index-filter 'git rm --cached --ignore-unmatch <path-to-your-file>' --prune-empty --tag-name-filter cat -- --all && git push origin --force --all
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 5. Sync with remote, overwrite local changes

```sh
git fetch origin && git reset --hard origin/master && git clean -f -d
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 6. List of all files till a commit

```sh
git ls-tree --name-only -r <commit-ish>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 7. Git reset first commit

```sh
git update-ref -d HEAD
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 8. List all the conflicted files

```sh
git diff --name-only --diff-filter=U
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 9. List of all files changed in a commit

```sh
git diff-tree --no-commit-id --name-only -r <commit-ish>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 10. Unstaged changes since last commit

```sh
git diff
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 11. Changes staged for commit

```sh
git diff --cached
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git diff --staged
```

## 12. Show both staged and unstaged changes

```sh
git diff HEAD
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 13. List all branches that are already merged into master

```sh
git branch --merged master
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 14. Quickly switch to the previous branch

```sh
git checkout -
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git checkout @{-1}
```

## 15. Remove branches that have already been merged with master

```sh
git branch --merged master | grep -v '^\*' | xargs -n 1 git branch -d
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git branch --merged master | grep -v '^\*\|  master' | xargs -n 1 git branch -d # will not delete master if master is not checked out
```

## 16. List all branches and their upstreams, as well as last commit on branch

```sh
git branch -vv
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 17. Track upstream branch

```sh
git branch -u origin/mybranch
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 18. Delete local branch

```sh
git branch -d <local_branchname>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 19. Delete remote branch

```sh
git push origin --delete <remote_branchname>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git push origin :<remote_branchname>
```

## 20. Delete local tag

```sh
git tag -d <tag-name>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 21. Delete remote tag

```sh
git push origin :refs/tags/<tag-name>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 22. Undo local changes with the last content in head

```sh
git checkout -- <file_name>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 23. Revert: Undo a commit by creating a new commit

```sh
git revert <commit-ish>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 24. Reset: Discard commits, advised for private branch

```sh
git reset <commit-ish>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 25. Reword the previous commit message

```sh
git commit -v --amend
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 26. See commit history for just the current branch

```sh
git cherry -v master
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 27. Amend author.

```sh
git commit --amend --author='Author Name <email@address.com>'
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 28. Reset author, after author has been changed in the global config.

```sh
git commit --amend --reset-author --no-edit
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 29. Changing a remote's URL

```sh
git remote set-url origin <URL>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 30. Get list of all remote references

```sh
git remote
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git remote show
```

## 31. Get list of all local and remote branches

```sh
git branch -a
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 32. Get only remote branches

```sh
git branch -r
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 33. Stage parts of a changed file, instead of the entire file

```sh
git add -p
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 34. Get git bash completion

```sh
curl -L http://git.io/vfhol > ~/.git-completion.bash && echo '[ -f ~/.git-completion.bash ] && . ~/.git-completion.bash' >> ~/.bashrc
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 35. What changed since two weeks?

```sh
git log --no-merges --raw --since='2 weeks ago'
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git whatchanged --since='2 weeks ago'
```

## 36. See all commits made since forking from master

```sh
git log --no-merges --stat --reverse master..
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 37. Pick commits across branches using cherry-pick

```sh
git checkout <branch-name> && git cherry-pick <commit-ish>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 38. Find out branches containing commit-hash

```sh
git branch -a --contains <commit-ish>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git branch --contains <commit-ish>
```

## 39. Git Aliases

```sh
git config --global alias.<handle> <command> 
git config --global alias.st status
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 40. Saving current state of tracked files without commiting

```sh
git stash
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git stash save
```

## 41. Saving current state of unstaged changes to tracked files

```sh
git stash -k
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git stash --keep-index
```



```sh
git stash save --keep-index
```

## 42. Saving current state including untracked files

```sh
git stash -u
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git stash save -u
```



```sh
git stash save --include-untracked
```

## 43. Saving current state with message

```sh
git stash save <message>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 44. Saving current state of all files (ignored, untracked, and tracked)

```sh
git stash -a
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git stash --all
```



```sh
git stash save --all
```

## 45. Show list of all saved stashes

```sh
git stash list
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 46. Apply any stash without deleting from the stashed list

```sh
git stash apply <stash@{n}>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 47. Apply last stashed state and delete it from stashed list

```sh
git stash pop
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git stash apply stash@{0} && git stash drop stash@{0}
```

## 48. Delete all stored stashes

```sh
git stash clear
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git stash drop <stash@{n}>
```

## 49. Grab a single file from a stash

```sh
git checkout <stash@{n}> -- <file_path>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git checkout stash@{0} -- <file_path>
```

## 50. Show all tracked files

```sh
git ls-files -t
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 51. Show all untracked files

```sh
git ls-files --others
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 52. Show all ignored files

```sh
git ls-files --others -i --exclude-standard
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 53. Create new working tree from a repository (git 2.5)

```sh
git worktree add -b <branch-name> <path> <start-point>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 54. Create new working tree from HEAD state

```sh
git worktree add --detach <path> HEAD
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 55. Untrack files without deleting

```sh
git rm --cached <file_path>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git rm --cached -r <directory_path>
```

## 56. Before deleting untracked files/directory, do a dry run to get the list of these files/directories

```sh
git clean -n
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 57. Forcefully remove untracked files

```sh
git clean -f
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 58. Forcefully remove untracked directory

```sh
git clean -f -d
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 59. Update all the submodules

```sh
git submodule foreach git pull
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git submodule update --init --recursive
```



```sh
git submodule update --remote
```

## 60. Show all commits in the current branch yet to be merged to master

```sh
git cherry -v master
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git cherry -v master <branch-to-be-merged>
```

## 61. Rename a branch

```sh
git branch -m <new-branch-name>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git branch -m [<old-branch-name>] <new-branch-name>
```

## 62. Rebases 'feature' to 'master' and merges it in to master 

```sh
git rebase master feature && git checkout master && git merge -
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 63. Archive the `master` branch

```sh
git archive master --format=zip --output=master.zip
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 64. Modify previous commit without modifying the commit message

```sh
git add --all && git commit --amend --no-edit
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 65. Prunes references to remote branches that have been deleted in the remote.

```sh
git fetch -p
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git remote prune origin
```

## 66. Retrieve the commit hash of the initial revision.

```sh
 git rev-list --reverse HEAD | head -1
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git rev-list --max-parents=0 HEAD
```



```sh
git log --pretty=oneline | tail -1 | cut -c 1-40
```



```sh
git log --pretty=oneline --reverse | head -1 | cut -c 1-40
```

## 67. Visualize the version tree.

```sh
git log --pretty=oneline --graph --decorate --all
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
gitk --all
```



```sh
git log --graph --pretty=format:'%C(auto) %h | %s | %an | %ar%d'
```

## 68. Visualize the tree including commits that are only referenced from reflogs

```sh
git log --graph --decorate --oneline $(git rev-list --walk-reflogs --all)
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 69. Deploying git tracked subfolder to gh-pages

```sh
git subtree push --prefix subfolder_name origin gh-pages
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 70. Adding a project to repo using subtree

```sh
git subtree add --prefix=<directory_name>/<project_name> --squash git@github.com:<username>/<project_name>.git master
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 71. Get latest changes in your repo for a linked project using subtree

```sh
git subtree pull --prefix=<directory_name>/<project_name> --squash git@github.com:<username>/<project_name>.git master
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 72. Export a branch with history to a file.

```sh
git bundle create <file> <branch-name>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 73. Import from a bundle

```sh
git clone repo.bundle <repo-dir> -b <branch-name>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 74. Get the name of current branch.

```sh
git rev-parse --abbrev-ref HEAD
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 75. Ignore one file on commit (e.g. Changelog).

```sh
git update-index --assume-unchanged Changelog; git commit -a; git update-index --no-assume-unchanged Changelog
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 76. Stash changes before rebasing

```sh
git rebase --autostash
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 77. Fetch pull request by ID to a local branch

```sh
git fetch origin pull/<id>/head:<branch-name>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git pull origin pull/<id>/head:<branch-name>
```

## 78. Show the most recent tag on the current branch.

```sh
git describe --tags --abbrev=0
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 79. Show inline word diff.

```sh
git diff --word-diff
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 80. Show changes using common diff tools.

```sh
git difftool [-t <tool>] <commit1> <commit2> <path>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 81. Don’t consider changes for tracked file.

```sh
git update-index --assume-unchanged <file_name>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 82. Undo assume-unchanged.

```sh
git update-index --no-assume-unchanged <file_name>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 83. Clean the files from `.gitignore`.

```sh
git clean -X -f
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 84. Restore deleted file.

```sh
git checkout <deleting_commit>^ -- <file_path>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 85. Restore file to a specific commit-hash

```sh
git checkout <commit-ish> -- <file_path>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 86. Always rebase instead of merge on pull.

```sh
git config --global pull.rebase true
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
#git < 1.7.9
git config --global branch.autosetuprebase always
```

## 87. List all the alias and configs.

```sh
git config --list
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 88. Make git case sensitive.

```sh
git config --global core.ignorecase false
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 89. Add custom editors.

```sh
git config --global core.editor '$EDITOR'
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 90. Auto correct typos.

```sh
git config --global help.autocorrect 1
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 91. Check if the change was a part of a release.

```sh
git name-rev --name-only <SHA-1>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 92. Dry run. (any command that supports dry-run flag should do.)

```sh
git clean -fd --dry-run
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 93. Marks your commit as a fix of a previous commit.

```sh
git commit --fixup <SHA-1>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 94. Squash fixup commits normal commits.

```sh
git rebase -i --autosquash
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 95. Skip staging area during commit.

```sh
git commit --only <file_path>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 96. Interactive staging.

```sh
git add -i
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 97. List ignored files.

```sh
git check-ignore *
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 98. Status of ignored files.

```sh
git status --ignored
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 99. Commits in Branch1 that are not in Branch2

```sh
git log Branch1 ^Branch2
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 100. List n last commits

```sh
git log -<n>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git log -n <n>
```

## 101. Reuse recorded resolution, record and reuse previous conflicts resolutions.

```sh
git config --global rerere.enabled 1
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 102. Open all conflicted files in an editor.

```sh
git diff --name-only | uniq | xargs $EDITOR
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 103. Count unpacked number of objects and their disk consumption.

```sh
git count-objects --human-readable
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 104. Prune all unreachable objects from the object database.

```sh
git gc --prune=now --aggressive
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 105. Instantly browse your working repository in gitweb.

```sh
git instaweb [--local] [--httpd=<httpd>] [--port=<port>] [--browser=<browser>]
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 106. View the GPG signatures in the commit log

```sh
git log --show-signature
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 107. Remove entry in the global config.

```sh
git config --global --unset <entry-name>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 108. Checkout a new branch without any history

```sh
git checkout --orphan <branch_name>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 109. Extract file from another branch.

```sh
git show <branch_name>:<file_name>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 110. List only the root and merge commits.

```sh
git log --first-parent
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 111. Change previous two commits with an interactive rebase.

```sh
git rebase --interactive HEAD~2
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 112. List all branch is WIP

```sh
git checkout master && git branch --no-merged
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 113. Find guilty with binary search

```sh
git bisect start                    # Search start 
git bisect bad                      # Set point to bad commit 
git bisect good v2.6.13-rc2         # Set point to good commit|tag 
git bisect bad                      # Say current state is bad 
git bisect good                     # Say current state is good 
git bisect reset                    # Finish search 

```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 114. Bypass pre-commit and commit-msg githooks

```sh
git commit --no-verify
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 115. List commits and changes to a specific file (even through renaming)

```sh
git log --follow -p -- <file_path>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 116. Clone a single branch

```sh
git clone -b <branch-name> --single-branch https://github.com/user/repo.git
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 117. Create and switch new branch

```sh
git checkout -b <branch-name>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git branch <branch-name> && git checkout <branch-name>
```

## 118. Ignore file mode changes on commits

```sh
git config core.fileMode false
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 119. Turn off git colored terminal output

```sh
git config --global color.ui false
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 120. Specific color settings

```sh
git config --global <specific command e.g branch, diff> <true, false or always>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 121. Show all local branches ordered by recent commits

```sh
git for-each-ref --sort=-committerdate --format='%(refname:short)' refs/heads/
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 122. Find lines matching the pattern (regex or string) in tracked files

```sh
git grep --heading --line-number 'foo bar'
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 123. Clone a shallow copy of a repository

```sh
git clone https://github.com/user/repo.git --depth 1
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 124. Search Commit log across all branches for given text

```sh
git log --all --grep='<given-text>'
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 125. Get first commit in a branch (from master)

```sh
git log --oneline master..<branch-name> | tail -1
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git log --reverse master..<branch-name> | head -6
```

## 126. Unstaging Staged file

```sh
git reset HEAD <file-name>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 127. Force push to Remote Repository

```sh
git push -f <remote-name> <branch-name>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 128. Adding Remote name

```sh
git remote add <remote-nickname> <remote-url>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 129. Show the author, time and last revision made to each line of a given file

```sh
git blame <file-name>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 130. Group commits by authors and title

```sh
git shortlog
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 131. Forced push but still ensure you don't overwrite other's work

```sh
git push --force-with-lease <remote-name> <branch-name>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 132. Show how many lines does an author contribute

```sh
git log --author='_Your_Name_Here_' --pretty=tformat: --numstat | gawk '{ add += <!-- @doxie.inject start -->; subs += <!-- @doxie.inject end -->; loc += <!-- @doxie.inject start --> - <!-- @doxie.inject end --> } END { printf "added lines: %s removed lines: %s total lines: %s
", add, subs, loc }' -
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git log --author='_Your_Name_Here_' --pretty=tformat: --numstat | awk '{ add += <!-- @doxie.inject start -->; subs += <!-- @doxie.inject end -->; loc += <!-- @doxie.inject start --> - <!-- @doxie.inject end --> } END { printf "added lines: %s, removed lines: %s, total lines: %s
", add, subs, loc }' - # on Mac OSX
```

## 133. Revert: Reverting an entire merge

```sh
git revert -m 1 <commit-ish>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 134. Number of commits in a branch

```sh
git rev-list --count <branch-name>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 135. Alias: git undo

```sh
git config --global alias.undo '!f() { git reset --hard $(git rev-parse --abbrev-ref HEAD)@{${1-1}}; }; f'
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 136. Add object notes

```sh
git notes add -m 'Note on the previous commit....'
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 137. Show all the git-notes

```sh
git log --show-notes='*'
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 138. Apply commit from another repository

```sh
git --git-dir=<source-dir>/.git format-patch -k -1 --stdout <SHA1> | git am -3 -k
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 139. Specific fetch reference

```sh
git fetch origin master:refs/remotes/origin/mymaster
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 140. Find common ancestor of two branches

```sh
git merge-base <branch-name> <other-branch-name>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 141. List unpushed git commits

```sh
git log --branches --not --remotes
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git log @{u}..
```



```sh
git cherry -v
```

## 142. Add everything, but whitespace changes

```sh
git diff --ignore-all-space | git apply --cached
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 143. Edit [local/global] git config

```sh
git config [--global] --edit
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 144. blame on certain range

```sh
git blame -L <start>,<end>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 145. Show a Git logical variable.

```sh
git var -l | <variable>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 146. Preformatted patch file.

```sh
git format-patch -M upstream..topic
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 147. Get the repo name.

```sh
git rev-parse --show-toplevel
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 148. logs between date range

```sh
git log --since='FEB 1 2017' --until='FEB 14 2017'
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 149. Exclude author from logs

```sh
git log --perl-regexp --author='^((?!excluded-author-regex).*)

## Other languages

[English ![external site][octicon-link-external]](http://git.io/git-tips) | [中文 ![external site][octicon-link-external]](https://github.com/521xueweihan/git-tips) | [Русский ![external site][octicon-link-external]](https://github.com/Imangazaliev/git-tips) | [한국어 ![external site][octicon-link-external]](https://github.com/mingrammer/git-tips) | [Tiếng Việt ![external site][octicon-link-external]](https://github.com/hprobotic/git-tips) | [日本語 ![external site][octicon-link-external]](https://github.com/isotai/git-tips)

## Tools

[git-tip ![external site][octicon-link-external]](https://www.npmjs.com/package/git-tip) - A handy CLI to make optimum use of these tips. ([Here in Docker container ![external site][octicon-link-external]](https://github.com/djoudi5/docker-git-tip))

---

Want to add your tips? Checkout [contributing.md](./contributing.md)

---

[octicon-arrow-up]: https://cdnjs.cloudflare.com/ajax/libs/octicons/8.1.3/svg/arrow-up.svg
[octicon-link-external]: https://cdnjs.cloudflare.com/ajax/libs/octicons/8.1.3/svg/link-external.svg

[toc]: #table-of-contents
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 150. Generates a summary of pending changes

```sh
git request-pull v1.0 https://git.ko.xz/project master:for-linus
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 151. List references in a remote repository

```sh
git ls-remote git://git.kernel.org/pub/scm/git/git.git
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 152. Backup untracked files.

```sh
git ls-files --others -i --exclude-standard | xargs zip untracked.zip
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 153. List all git aliases

```sh
git config -l | grep alias | sed 's/^alias\.//g'
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>


__Alternatives:__

```sh
git config -l | grep alias | cut -d '.' -f 2
```

## 154. Show git status short

```sh
git status --short --branch
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 155. Checkout a commit prior to a day ago

```sh
git checkout master@{yesterday}
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 156. Push a new local branch to remote repository and track

```sh
git push -u origin <branch_name>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 157. Change a branch base

```sh
git rebase --onto <new_base> <old_base>
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

## 158. Use SSH instead of HTTPs for remotes

```sh
git config --global url.'git@github.com:'.insteadOf 'https://github.com/'
```

<small>[![Back to table of contents][octicon-arrow-up] toc][toc]</small>

<!-- Don’t remove or change the comment below – that can break automatic updates. More info at <http://npm.im/doxie.inject>. -->
<!-- @doxie.inject end -->

## Other languages

[English ![external site][octicon-link-external]](http://git.io/git-tips) | [中文 ![external site][octicon-link-external]](https://github.com/521xueweihan/git-tips) | [Русский ![external site][octicon-link-external]](https://github.com/Imangazaliev/git-tips) | [한국어 ![external site][octicon-link-external]](https://github.com/mingrammer/git-tips) | [Tiếng Việt ![external site][octicon-link-external]](https://github.com/hprobotic/git-tips) | [日本語 ![external site][octicon-link-external]](https://github.com/isotai/git-tips)

## Tools

[git-tip ![external site][octicon-link-external]](https://www.npmjs.com/package/git-tip) - A handy CLI to make optimum use of these tips. ([Here in Docker container ![external site][octicon-link-external]](https://github.com/djoudi5/docker-git-tip))

---

Want to add your tips? Checkout [contributing.md](./contributing.md)

---

[octicon-arrow-up]: https://cdnjs.cloudflare.com/ajax/libs/octicons/8.3.0/svg/arrow-up.svg
[octicon-link-external]: https://cdnjs.cloudflare.com/ajax/libs/octicons/8.3.0/svg/link-external.svg
[octicon-terminal]: https://cdnjs.cloudflare.com/ajax/libs/octicons/8.3.0/svg/terminal.svg

[toc]: #table-of-contents