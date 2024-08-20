## Brief Description

This project will produce a web application for conducting and managing polls. The application will allow users to view, vote on, and see results for polls. It will include features such as vote tracking, result visualization, and authentication. For detailed requirements and vision, refer to the Requirements & Vision documents.

## Software Process

* **Process**: Iterative & Incremental
* **Iterations Duration**: Each iteration lasts one week.
* **Management of Work Products**: Use Git and GitHub Flow for version control, task management, and issue tracking.

## Quality Assurance Plan

* **Testing**: Unit tests will be used to ensure the functionality of individual components, including methods for publication status and voting permissions.
* **Review**: Code reviews will be conducted at the end of each iteration to ensure code quality and adherence to requirements.

## Timeline
| Iteration                             | Features       |
|:--------------------------------------:|--------------------|
|   1         | Display a list of poll questions.           |
|         | Each poll question is linked to a page that displays the question and a list of choices.      |
|               |  Visitor can choose a poll question and vote on it. His/her vote is counted toward the total.            |
|              | Visitor can see the total votes for each choice on a poll question after voting.          |
|                | Every poll has a publication date (start date) and is only visible on or after that date.           |
|                | The poll questions and responses are saved in a database.           |
|                | Polls can be added or changed using the admin interface.          |
|    2            | A poll has an end date. No voting is allowed after the end date.           |
|                | Question has methods for `is_published` and `can_vote` with unit tests.          |
|                | The polls index allows visitors to navigate directly to the poll results page.          |
|                | Improve formatting of the poll detail page and poll results page.          |
|                | If a visitor enters the URL of an unpublished poll, they are redirected to the polls list page.          |
|                | Sensitive configuration data is separated from code.          |
|                | Automatic running of unit tests.          |
|                | Automatic code coverage to measure how well unit tests cover the code.          |
|     3           | Add authentication in order to vote. A visitor must first authenticate (log in).          |
|                | Unauthenticated visitors cannot vote. In this case, a poll's detail page has a link to login.          |
|                | A visitor can change his/her vote on a poll during the voting period, and his/her new vote replaces old vote.          |
|                | If a user selects a poll he already voted for, the list of choices shows which choice he/she previously selected.          |
|                | Add a link to “Login” or “Logout” to the polls index page.          |
|       4         | Create data fixtures for initial users and polls data.          |
|                | Write installation instructions for the application.         |
|                | Add “How to Run” instructions that include using the virtual env.          |
|                | Review and cleanup all code.         |

## Milestones

| **Iteration** | **Milestones**                                                                                     |
|---------------|---------------------------------------------------------------------------------------------------|
| 1             | - Display active polls and allow voting.<br> - Show total votes and ensure persistence across restarts. |
| 2             | - Display poll end dates.<br> - Allow result viewing without voting.<br> - Enable navigation back to the poll list. |
| 3             | - Implement user login, logout, and signup.<br> - Ensure one vote per poll and display previous votes.<br> - Improve UI graphics. |
| 4             | - Provide initial data fixtures and installation instructions.<br> - Final review and code cleanup. |

## Technology and Tools

* **Programming Language**: Python
* **Web Framework**: Django
* **Version Control**: Git and GitHub for source code repository, issue tracking, and automatic testing.
* **Documentation**: GitHub Wiki for project documents.
* **Project Management**: GitHub Project for backlog, task planning, and iteration work management.
* **Code Editor**: Vim
* **Testing Framework**: `unittest` for unit testing.
* **Database**: Django's built-in database system (or specify another if applicable).
* **Web Server**: Django's built-in development server (or specify another if applicable).