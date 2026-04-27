# GitHub

### GitHub Issues Process

* A new milestone is created for each week of work.
* New issues must be created with:
  * Title and description
  * Priority
  * Due date
  * Milestone (current week)
  * Labels (usually `frontend`, `backend`, `bug`, `enhancement`)
* New issues are placed in the **Ready** column when they are fully described and agreed by the team.
* An issue is moved to the **In progress** column when:
  * It has at least one assignee
  * A development branch has been created for it
* For larger or more complex tasks, the assignee should create sub-issues (linked to the main issue) and is responsible for defining, maintaining and closing these sub-issues
* When the implementation is finished and a pull request (PR) is opened, the issue is moved to the **In review** column, but it stays open.
* There should be a commit or PR with `closes #<issueID> - <Issue title>` so that the issue is automatically closed when the PR is merged into the default branch (`main`).
* After the PR is merged into `main`, the issue is considered done and moved to the **Done** column.
* If an issue is not closed by its due date or the milestone due date, it is moved to the next week's milestone, with a short explanation in the milestone description.
* **Assignee of the issue moves the issue across different columns**
### GitHub Branching Rules

* The main branch is called `main`.
* Direct pushes to `main` are not allowed; all changes must go through pull requests (PRs).
>  **Removed**:
> * There are two long‑lived support branches:
>    * `frontend` – main integration branch for frontend work
>    * `backend` – main integration branch for backend work
> * The `frontend` and `backend` branches are regularly updated from `main` (at least once per week or in the week after).

### Creating Feature and Bugfix Branches

* Development branches are created from `frontend`, `backend`, or `main`, depending on where the change belongs.
* Branches must be linked to a specific issue.
* Naming convention:
  * For enhancements (features):
    > **Removed**:
    > * `feature/frontend/<short-title>`
    > * `feature/backend/<short-title>`
    * `feature/<short-title>-<issueID>` (if it touches both `frontend` and `backend` or is generic)
    * Examples:
      * `feature/frontend/homescreen`
      * `feature/backend/parking-api-linking`
      * `feature/authentication`
  * For improvments which are not features:
    * `improvment/<short-title>`
  * For bugs:
    * `bug/frontend/<short-title>`
    * `bug/backend/<short-title>`
    * `bug/<short-title>` (if it touches both `frontend` and `backend` or is generic)
    * Examples:
      > * `bug/frontend/map-crash-41`
      > * `bug/backend/wrong-pricing-32`
      * `bug/login-fails-9`

### Pull Request Workflow

* Each branch is merged via a pull request to its target branch (`frontend`, `backend`, or `main`).
  * Merging feature or bug branches with other feature or bug branches is done in special or specific circumstances (e.g. new issue created that needs work from both branches but not ready for the `backend` or `frontend` branch) 
* A PR must contain:
  * Short, clear description of what was done
  * Reference to the related issue or a commit referencing the related issue in its branch (`Closes #<issueID> - <Issue short title>`)
* At least one team member other than the author must review the PR.
* The PR author must address all review comments before the PR is approved.
* After approval, the PR is merged
* After merging to `frontend` or `backend`, those branches are periodically merged into `main` according to the team’s release schedule.