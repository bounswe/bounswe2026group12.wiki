```mermaid
sequenceDiagram
    autonumber
    actor User as User
    participant RDP as Recipe Detail Page
    participant Auth as Auth Service
    participant MsgSvc as Message Service
    participant NotifSvc as Notification Service

    User->>RDP: Click "Contact the Cook"

    RDP->>Auth: Check session
    alt Not logged in
        Auth-->>User: Redirect to Register/Login
        
        alt Register
            User->>Auth: Submit registration form
            Auth->>Auth: Validate fields
            Note over Auth: alt Invalid
            Auth-->>User: Show validation errors
        else Login
            User->>Auth: Submit login form
            Auth->>Auth: Validate credentials
            Note over Auth: alt Invalid
            Auth-->>User: Show error: incorrect credentials
        end

        Auth-->>User: Authentication successful
        Auth-->>RDP: Redirect back (with session)
    end

    RDP-->>User: Show message input interface

    User->>RDP: Write & submit question
    RDP->>RDP: Validate message not empty
    alt Message is empty
        RDP-->>User: Show error: message required
    end

    RDP->>MsgSvc: Send message (senderId, receiverId, recipeId, content, timestamp)

    alt Delivery failure
        MsgSvc-->>User: Show error: retry
        User->>RDP: Retry submission
    end

    MsgSvc-->>RDP: Message stored successfully
    RDP-->>User: Show confirmation notification

    MsgSvc->>NotifSvc: Trigger cook notification
    NotifSvc-->>RDP: Notify cook of new message
```