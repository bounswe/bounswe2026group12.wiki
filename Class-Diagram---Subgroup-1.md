# Class Diagram

## Scenario 1: Connecting with the Cook (Q&A on Recipe)

### Identified Use Cases and Key Classes

The following classes were identified by analyzing the fundamental use cases in Scenario 1:

| Use Case | Key Classes Involved |
|---|---|
| View Recipe Page | `Recipe`, `User` |
| View Q&A Section | `Recipe`, `Question`, `Reply` |
| Ask Question on Recipe | `StudentLearner`, `Question` |
| Reply to Question | `Cook`, `Reply` |
| Mark Reply as Helpful | `StudentLearner`, `Reply` |
| Question Notification | `Notification` |
| Reply Notification | `Notification` |

### Elementary Classes

**User** — Base class for all authenticated actors. Holds identity and authentication data.

**StudentLearner** — Extends `User`. Can view recipe pages, ask questions, and mark replies as helpful.

**Cook** — Extends `User`. Can view recipe pages and Q&A sections, and reply to questions.

**Recipe** — Core content entity. Owns a Q&A section consisting of questions and replies.

**Question** — Created by a `StudentLearner` on a specific `Recipe`. Can have multiple replies.

**Reply** — Created by a `Cook` in response to a `Question`. Can be marked helpful by a `StudentLearner`.

**Notification** — Triggered automatically when a question is asked or a reply is posted. Type field distinguishes between `QUESTION_NOTIFICATION` and `REPLY_NOTIFICATION`.

### Class Diagram

```mermaid
classDiagram
    class User {
        +int id
        +String username
        +String email
        -String passwordHash
        +String role
        +DateTime createdAt
        +login()
        +logout()
    }

    class StudentLearner {
        +viewRecipePage(recipeId)
        +askQuestion(recipeId, content)
        +markReplyAsHelpful(replyId)
    }

    class Cook {
        +viewRecipePage(recipeId)
        +viewQASection(recipeId)
        +replyToQuestion(questionId, content)
    }

    class Recipe {
        +int id
        +String title
        +String description
        +int authorId
        +DateTime createdAt
        +getQASection()
    }

    class Question {
        +int id
        +String content
        +int authorId
        +int recipeId
        +DateTime createdAt
        +ask()
        +getReplies()
    }

    class Reply {
        +int id
        +String content
        +int authorId
        +int questionId
        +boolean isMarkedHelpful
        +DateTime createdAt
        +markAsHelpful()
    }

    class Notification {
        +int id
        +String type
        +int recipientId
        +String message
        +boolean isRead
        +DateTime createdAt
        +send()
        +markAsRead()
    }

    User <|-- StudentLearner
    User <|-- Cook
    Cook "1" --> "*" Recipe : creates
    Recipe "1" --> "*" Question : has
    Question "1" --> "*" Reply : has
    StudentLearner --> Question : asks
    Cook --> Reply : creates
    Question --> Notification : triggers
    Reply --> Notification : triggers
```

### Design Notes

- `Notification` is modeled as a single class with a `type` field to cover both `Question Notification` and `Reply Notification` from the use case diagram.
- `StudentLearner` and `Cook` inherit common identity and authentication behavior from `User`.
- Fields and methods are kept at an elementary level; persistence and validation details are deferred to later design stages.
