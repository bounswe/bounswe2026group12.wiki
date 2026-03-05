```mermaid
sequenceDiagram
    actor User as User
    actor Cook
    participant RDP as Recipe Detail Page
    participant Auth as Auth Service
    participant QnASvc as Q&A Service
    participant NotifSvc as Notification Service

    User->>RDP: Click "Contact the Cook" / Q&A Section

    RDP->>Auth: Check session
    alt Not logged in
        Auth-->>User: Redirect to Register/Login
        alt Register
            User->>Auth: Submit registration form
            Auth->>Auth: Validate fields
            alt Invalid
                Auth-->>User: Show validation errors
            end
        else Login
            User->>Auth: Submit login form
            Auth->>Auth: Validate credentials
            alt Invalid
                Auth-->>User: Show error: incorrect credentials
            end
        end
        Auth-->>User: Authentication successful
        Auth-->>RDP: Redirect back (with session)
    end

    RDP->>QnASvc: Check if Q&A enabled for recipe
    alt Q&A disabled by Cook
        QnASvc-->>RDP: Q&A section unavailable
        RDP-->>User: Show notice: "Cook has disabled questions on this recipe"
    end

    RDP-->>User: Show Q&A section & message input
    User->>RDP: Type & submit question
    RDP->>RDP: Validate message not empty
    alt Message is empty
        RDP-->>User: Show error: message required
    end

    RDP->>QnASvc: Post question (senderId, recipeId, content, timestamp)
    alt Submission failure
        QnASvc-->>User: Show error: retry
        User->>RDP: Retry submission
    end
    QnASvc-->>RDP: Question posted successfully
    RDP-->>User: Show question in Q&A section

    QnASvc->>NotifSvc: Trigger cook notification (new question on recipe)
    NotifSvc-->>Cook: Push notification: "New question on your recipe"

    rect rgb(240, 240, 255)
        Note over User,NotifSvc: Later: Cook Replies
        Cook->>RDP: Open recipe Q&A section
        Cook->>RDP: Write & submit reply to question
        RDP->>QnASvc: Post reply (cookId, questionId, content, timestamp)
        QnASvc-->>RDP: Reply posted successfully
        RDP-->>Cook: Show reply in Q&A thread
        QnASvc->>NotifSvc: Trigger student notification (reply received)
        NotifSvc-->>User: Push notification: "Chef replied to your question"
    end

    rect rgb(240, 255, 240)
        Note over User,NotifSvc: User Reads Reply
        User->>RDP: Click notification → open Q&A thread
        RDP-->>User: Display cook's reply
        User->>QnASvc: Click "Helpful" on reply
        QnASvc->>QnASvc: Increment helpful count
        QnASvc-->>RDP: Update helpful count
        RDP-->>User: Show updated "Helpful" state on reply
    end
```