## <a name="git-checkout"></a>**`git checkout BRANCH`**

- Changes your current branch to `BRANCH`.
- <a name="git-checkout-b"></a>Providing a `-b BRANCH_NAME` flag creates a new branch and changes the current branch to the created branch. Equivalent to:

  ```bash
  git branch BRANCH_NAME
  git checkout BRANCH_NAME
  ```

## <a name="git-pull"></a>**`git pull [REMOTE BRANCH]`**

- Equivalent to [`git fetch`](#git-fetch) followed by a [`git merge`](#git-merge)` REMOTE/CURRENT_BRANCH`. Merges the current upstream branch if no remote branch is specified.

## <a name="git-fetch"></a>**`git fetch [REMOTE]`**

- Updates your remote branches. Fetches from the current upstream remote if REMOTE is not specified.

  Fetch objects from `origin` (default remote repository):

  ```
  git fetch
  ```

  Explicitly fetch objects from remote `origin`:

  ```
  git fetch origin
  ```

  You usually would not need to specify the remote when fetching unless you have multiple Git servers.

## <a name="git-merge"></a>**`git merge LOCAL_BRANCH|REMOTE/BRANCH`**

- Merges changes from LOCAL_BRANCH or REMOTE/BRANCH to your current branch.

  Merge your local `master` branch to your current branch:

  ```bash
  git merge master
  ```

  Merge `feat/allow-following` from remote `origin` to your current branch:

  ```bash
  git merge origin/feat/allow-following
  ```

## <a name="git-branch"></a>**`git branch BRANCH_NAME`**

- Creates a local branch from your current branch named `BRANCH_NAME`

## <a name="git-add"></a>**`git add [FILES...]`**

- Adds file(s) to the staging area. This is different from `commit`, which is usually the step after you're done making changes to the staged files.

  To stage individual files:

  ```bash
  git add CHANGED_FILE(S)...
  ```

  To unstage individual files:

  ```bash
  git reset CHANGED_FILE(S)...
  ```

  To stage all changes in the current directory:

  ```bash
  git add .
  ```

  To unstage all changes in the current directory:

  ```bash
  git reset .
  ```

  To unstage **all** changes:

  ```bash
  git reset
  ```

## <a name="git-commit"></a>**`git commit`**

- Creates a record of your changes to the repository.

## <a name="git-push"></a>**`git push`**

- Publish changes to a remote repository

  To publish a new remote branch:

  ```bash
  git push --set-upstream origin BRANCH_NAME
  ```

  where `BRANCH_NAME` is the name of your branch.

  To update an existing remote branch:

  ```bash
  git push
  ```
