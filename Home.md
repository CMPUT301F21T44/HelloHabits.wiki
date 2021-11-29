# Welcome to the HelloHabits wiki!

This contains all information about the CMPUT 301 Project by this team.

# Team

| Name            | CCID     | GitHub        |
| --------------- | -------- | ------------- |
| Charles Ancheta | cancheta | cbebe         |
| Ashutosh Lamba  | alamba   | ashutoshlamba |
| Kynan Sorochan  | krosocha | krosocha      |
| Chenxuan Wang   | chenxuan | CxLeo         |
| Mark Jia        | mjia     | mosaicthej    |

# Project Deliverables

## Part 2 - Preparation - 15 October 2021

[**Product Backlog**](https://github.com/CMPUT301F21T44/HelloHabits/projects/1)

[**Object-Oriented Analysis**](https://github.com/CMPUT301F21T44/HelloHabits/blob/ProjectPart2/doc/CRC.md)

[**User Interface Mockups**](https://github.com/CMPUT301F21T44/HelloHabits/tree/ProjectPart2/doc/mockups)

[**Storyboard Sequence**](https://github.com/CMPUT301F21T44/HelloHabits/blob/ProjectPart2/doc/storyboard_draft.md)

**Tool use:**

- This wiki

## Part 3 - Half-Way Checkpoint - 5 November 2021

**Addressing Feedback**

> OOP Analysis: Missing requirements. Who is responsible for listing users or how do users search for other users to follow?

We modified the `Social` class and added the "list the users that one can follow" responsibility. This will be implemented by the Final checkpoint.

> Habbits don't need to know which habbit events belong to them?

We modified the `Habit` CRC card to include the responsibility of knowing which events belong to a `Habit`, listing `HabitEvent` as a collaborator.

> Visual indicators mentioned in Social but Habbits don't seem to have any sort of strength/visual indicator.

By knowing how many `HabitEvents` belong to a `Habit`, it can calculate the consistency of the habit and can then be displayed using a 3-tier visual indicator (red: < 50%, orange: >= 50% and < 75%, green: >= 75%).

**Code Base of Prototype**

See [`Part3`](https://github.com/CMPUT301F21T44/HelloHabits/tree/ProjectPart3) branch for the Part 3 code base.

**Code Documentation**

Our code uses JavaDoc documentation. Due to `javadoc` program errors, we were not able to compile generated JavaDoc.

**Test Cases**

Complete intent testing for Login, Habit, Habit Event. Unit testing for utility classes.

**Object-Oriented Design**

- [UML Diagrams](https://github.com/CMPUT301F21T44/HelloHabits/tree/ProjectPart3/doc/UML)
- [CRC cards](https://github.com/CMPUT301F21T44/HelloHabits/blob/ProjectPart3/doc/CRC.md)

[**Product Backlog**](https://github.com/CMPUT301F21T44/HelloHabits/projects/1)

[**User Interface Mockups**](https://github.com/CMPUT301F21T44/HelloHabits/tree/ProjectPart3/doc/mockups)

[**Storyboard Sequences**](https://github.com/CMPUT301F21T44/HelloHabits/blob/ProjectPart3/doc/storyboard_draft.md)

**Sprint Planning and Reviews**

- Our team's sprint planning is done using GitHub [Milestones](https://github.com/CMPUT301F21T44/HelloHabits/milestones?direction=desc&sort=due_date&state=closed).

- [Meeting minutes](https://github.com/CMPUT301F21T44/HelloHabits/wiki/Meeting-Minutes)

**Demonstration**

- To be done after Reading Week (November 16?)

**Tool Use**

- Still this wiki

## Part 4 - Final Checkpoint - 29 November 2021

**Addressing Feedback**

> Code Base: Didn't see login/Login doesn't work.

We have fixed the 'Login' page so that it works to sign in and register, as well as save a users password on their device.

> Habits didn't delete.

We fixed the problems with interacting with 'FireBase' so that you can add, edit, and delete a 'Habit' properly.

> Code Documentation: More descriptive javadoc is expected.

We improved the descriptiveness of our 'javadocs'.

> Test Case: Have a set of unit tests that test the logic behind the UI.

We have added tests to different 'UI' models to test their logic.

> Object-Oriented Design: Create an additional global/single UML diagram with these details.

Added a global UML diagram.

> Sprint Planning: Some meeting points sound like they are from a single person's perspective.

We edited the wording to make it have more of a group perspective.

**Code Base of Prototype**

See ['Part4'] branch for the Part 4 code base.

**Code Documentation**

Our code uses JavaDoc documentation.  Due to 'javadoc' program errors, we were not able to compile generated JavaDoc.

**Test Cases**

Complete intent testing for Login, Habit, Habit Event.  Unit testing for utility and UI classes.

**Object-Oriented Design**

- [UML Diagrams]
- [CRC cards]

[**Product Backlog**](https://github.com/CMPUT301F21T44/HelloHabits/projects/1)

[**User Interface Mockups**]

[**Storyboard Sequences**]

**Sprint Planning and Reviews**

- Our team's sprint planning is done using GitHub [Milestones](https://github.com/CMPUT301F21T44/HelloHabits/milestones?direction=desc&sort=due_date&state=closed).

- [Meeting minutes](https://github.com/CMPUT301F21T44/HelloHabits/wiki/Meeting-Minutes)

**Demonstration**

- To be done during our lab on November 30, 2021

**Tool Use**

- Still this wiki

