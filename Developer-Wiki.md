This guide outlines the Git strategy and best practices for managing branches, commits, and pull requests (PRs) in our development workflow.

## Branching Strategy

### Main Branches
- **`master`**: This branch is reserved for releases. Only production-ready code should be merged here.
- **`develop`**: The main branch for ongoing development. All feature branches should be merged into `develop`.

### Feature and Bugfix Branches
- **Feature Branches**: Created for new tasks and enhancements. Branch names follow the convention: `feature/FE-15-Cars-Assignment-For-Admin`.
- **Bugfix Branches**: Created for fixing bugs. Branch names follow the convention: `bugfix/FE-15-Cars-Assignment-For-Admin`.

    - **Branch Naming Conventions**:
        - **Prefix**:
            - `FE`: Frontend-related task.
            - `BE`: Backend-related task.
            - `DB`: Database-related task.
            - `DevOps`: DevOps-related task.
        - **Task Type**:
            - `feature`: For new features or user stories.
            - `bugfix`: For bug fixes.
        - **Task Number**: Each branch should include the task number and a brief description of the task.
        - **Example**: `feature/FE-15-Cars-Assignment-For-Admin`

- **Quick Wins**: For small tasks or bugfixes that involve a few lines of code, branch names can include multiple task numbers:  
  `bugfix/FE-15_16_18_20-Quick-Wins-Car-Assignment-and-Admin-Panel`

## Workflow Process

### Creating and Merging Branches
1. **Create a Branch**: For each task or bug, create a new branch from `develop`.
2. **Rebase Regularly**: If `develop` changes while working on your branch, rebase your branch onto the latest `develop` and resolve any conflicts locally.
3. **Force Push**: After rebasing, use a force push (`git push -f`) to update your branch.

### Pull Requests
1. **Create a PR**: Once your task is complete, create a PR to merge your branch into `develop`.
2. **Link to Task**: Include links to the relevant task(s) in the PR description.
3. **Code Review**: Every PR must be reviewed before merging. Ensure that the reviewer checks out the branch locally if needed.
4. **Merge and Update Status**: Upon approval and merging, move the task to the `Done` column in GitHub. If it was the last task in a user story, move the story to `Done` as well.

### Commit Strategy
- **Commit Message Format**:
    - `[TaskID]: Brief description of the task`
    - **Example**: `[15]: Cars Assignment for Admin`

### Status Tracking
- **Task Status**:
    - `In Progress`: When work begins.
    - `In Review`: When the PR is ready for review.
    - `Done`: After the PR is merged.

### Important Notes
- Always keep an eye on changes in the `develop` branch and rebase your branch as necessary to stay up to date.
- Reviewers should test branches locally where applicable.
- Always check your code quality with such tools as **sonar**, **prettier**.