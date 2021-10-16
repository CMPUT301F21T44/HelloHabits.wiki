# Project Git and Github Workflow

We will be using the Feature Branches Git workflow for this project. This means that we will create a branch from `master` and then work on a fix/feature inside the branch. After finishing the development of the fix/feature, we then create a pull request on Github to be reviewed by another team member before getting merged to the `master` branch.

## <a name="git-articles"></a>Git Commit Articles

Two good articles about Git commits to easily communicate changes to the rest of the team:

[How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)
[Atomic Commits](https://www.freshconsulting.com/insights/blog/atomic-commits/)

# Workflow Steps

1. [Assign one of the open issues to yourself](#assign)
2. [Create the fix/feature branch on your machine](#branch)
3. [Develop fix/feature on the branch](#develop)
4. [Create a pull request](#pull-request)
5. [Merge changes](#merge-changes)

If you've read the [linked articles](#git-articles), you should know that the best way to use `git` is through the command line. All `git` instructions in this guide will be using the CLI.

## <a name="assign"></a>Assign one of the open issues to yourself

1. Go to the "Issues" section of our project on Github.
2. Look for an issue that you want to work on and go to its page.
3. On the right side of the issue page, there is an "Assignees" section. Click on the "assign yourself" link to assign the issue to yourself. If you want to assign the issue to someone else, click on "Assignees" and search for the name of the user to which you want to assign the issue.
4. Go to the "HelloHabits" project and move the issue you're working on from "To do" to "In progress".

## <a name="branch"></a>Create the fix/feature branch on your machine

1. Make sure that your local `master` branch is updated and you are checked out to `master`.

   Change branch to `master` using [`git checkout`](#git-checkout):

   ```bash
   git checkout master
   ```

   Update your local `master` branch using [`git pull`](#git-pull):

   ```bash
   git pull
   ```

   `git pull` updates your remote branches and merges new changes to your local branch. It is a combination of `git fetch` and `git merge REMOTE/BRANCH`.

2. Create a new branch from `master`.

   Using a single [`git checkout -b`](#git-checkout-b) command:

   ```bash
   git checkout -b BRANCH_NAME
   ```

   where `BRANCH_NAME` is the name of the branch. Branches MUST have descriptive names that start with either the `fix/` or `feat/` prefixes (e.g. `fix/habit-delete-issue` or `feat/follow-doer`).

## <a name="develop"></a>Develop fix/feature on the branch

1. Make changes to the code, following the principles of [atomic commits](https://www.freshconsulting.com/insights/blog/atomic-commits). **Make sure to [format](https://stackoverflow.com/questions/16580171) and [lint](https://developer.android.com/studio/write/lint) your code!**

   To format code in Android Studio:

   - Windows: Ctrl + Alt + L
   - Linux: Ctrl + Shift + Alt + L
   - Mac: Option + Command + L

   To lint your code, use the Gradle wrapper to invoke the `lint` task.  
    From the root directory of the project:

   - On Windows: `gradlew lint`
   - On Linux or Mac: `./gradlew lint`

2. Stage your changes by using the [`git add`](#git-add) command.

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

   **Make sure that you're creating atomic commits and not grouping unrelated changes together in a single commit.**

3. Commit your changes using the [`git commit`](#git-commit) command. Make sure to read the article on [how to write a Git commit messages](https://chris.beams.io/posts/git-commit/) if you still haven't.

4. Repeat steps 1-3 until you are ready to push your changes upstream and make it visible online.

   To publish a new remote branch:

   ```bash
   git push --set-upstream origin BRANCH_NAME
   ```

   where `BRANCH_NAME` is the name of your branch.

   To update an existing remote branch:

   ```bash
   git push
   ```

   This step is important if you're collaborating with another team member in the same branch.

   If you want to check out to another team member's branch:

   ```bash
   git checkout BRANCH_NAME
   ```

   where `BRANCH_NAME` is the name of the team member's remote branch. To list all branches (local and remote), run `git branch -a`. Confirm that your remote branches are up to date by running `git fetch`.

   Ideally, you should only have a small, single commit per pull request. This ensures that the reviewer will be able to comprehend the changes that were made and carefully review the commit.

## <a name="pull-request"></a>Create a pull request

- Once a feature or a fix is finished, it should be merged to the `master` branch for everyone else to apply to their local repositories. You can create a pull request on Github by going to your remote branch and clicking on the "Contribute" dropdown and clicking "Open pull request".

  - If you recently pushed changes to your branch, there might be a notification at the top of the repository page saying "BRANCH_NAME had recent pushes XX ago". You can then simply click "Compare & pull request".

- Make sure that your pull request fulfills these requirements:

  - The commit message follows the guidelines
  - Tests for the changes have been added for bug fixes/features
  - Docs have been added/updated for bug fixes/features

- Add a guide for the reviewer on how to test the changes that you've made. For example:

  ```
  To test:

   - Check out this branch and build app.
   - Go to the View Habit Details screen and create a new `HabitEvent`.
   - Test that the new `HabitEvent` is displayed in the View Habit Details screen after creating.
  ```

  Add screenshots for UI issues to make it easier to verify expected appearance.

- Add closing keywords for the issue that you're working on (e.g. Closes #XX.) somewhere in the body of your pull request message. This makes sure that the issue is automatically closed when the pull request is merged (and moves the issue in the Github Projects from "In Progress" to "Done").

- Assign another team member to review your pull request. Make sure that the reviewer you're assigning is not someone that contributed to the pull request.

  **NOTE:** In the future, we will disable merging unreviewed pull requests to ensure that `master` is not broken.

## <a name="merge-changes"></a>Merge changes

Code review ensures the integrity of the code base and encourages transfer of knowledge between team members (to both the reviewer and the reviewee). Everyone will eventually be assigned to review the pull request of another team member.  
If you're a reviewer, make sure that the pull request maintains high quality code by continuing to follow:

- [Java code conventions](https://www.oracle.com/java/technologies/javase/codeconventions-contents.html)
- [SOLID Principles](https://en.wikipedia.org/wiki/SOLID)
- The chosen architecture's conventions

Feel free to make comments on parts of the code that you don't understand or seem questionable.
After looking thoroughly at the code, you can either approve the existing changes or require new changes before merging the pull request.

# Appendix: Git Commands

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
