# Git Commands

<a name="git-checkout"></a>**`git checkout BRANCH`**

- Changes your current branch to `BRANCH`.
- <a name="git-checkout-b"></a>Providing a `-b BRANCH_NAME` flag creates a new branch and changes the current branch to the created branch. Equivalent to:

  ```bash
  git branch BRANCH_NAME
  git checkout BRANCH_NAME
  ```

<a name="git-pull"></a>**`git pull [REMOTE BRANCH]`**

- Equivalent to [`git fetch`](#git-fetch) followed by a [`git merge`](#git-merge)` REMOTE/CURRENT_BRANCH`. Merges the current upstream branch if no remote branch is specified.

<a name="git-fetch"></a>**`git fetch`**

- Updates your remote branches.

<a name="git-merge"></a>**`git merge LOCAL_BRANCH|REMOTE/BRANCH`**

- Merges changes from LOCAL_BRANCH or REMOTE/BRANCH to your current branch.

<a name="git-branch"></a>**`git branch BRANCH_NAME`**

- Creates a local branch from your current branch named `BRANCH_NAME`

<a name="git-add"></a>**`git add [FILES...]`**

- Adds file(s) to the staging area. This is different from `commit`, which is usually the step after you're done making changes to the staged files.

<a name="git-commit"></a>**`git commit`**

- Creates a record of your changes to the repository.
