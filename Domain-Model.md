## Iteration 1 Domain Model

This domain model represents the relationship between the question class and the choice class in iteration 1. <br>
The relationship is such that each choice is a response to a question. Multiple choices can be associated with a single question, and each choice can receive votes from respondents.

![Iteration 1 Domain Model](https://github.com/TAGCH/ku-polls/blob/main/class_diagram/Iteration%201%20Domain%20Model.png)

## Iteration 3 Domain Model

- **Question**: Represents a survey or poll question.
* Relationship: One question can have multiple choices (one-to-many relationship).
- **Choice**: Represents a possible answer or option for a question.
Relationship: Each choice can receive multiple votes (one-to-many relationship with Vote).
- **Vote**: Represents a user's vote for a choice.
Relationship: Each vote is linked to one choice and one user (many-to-one relationships).
- **User**: Represents an individual who can cast a vote.
Relationship: Each vote is made by a single user.

![Iteration 3 Domain Model](https://github.com/TAGCH/ku-polls/blob/main/class_diagram/Iteration%203%20Domain%20Model.png)
