```mermaid
erDiagram
    USER ||--o{ SERVER : "Owns"
    USER ||--o{ CHANNEL : "Owns"
    USER ||--o{ MESSAGE : "Sends"
    USER ||--o{ REACTION : "Adds"
    SERVER ||--|{ CHANNEL : "Contains"
    CHANNEL ||--|{ MESSAGE : "Contains"
    MESSAGE ||--|{ REACTION : "Has"

    USER {
        string id PK
        string name
    }
    SERVER {
        string id PK
        string name
        string ownerId FK
    }
    CHANNEL {
        string id PK
        string name
        string serverId FK
        string ownerId FK
    }
    MESSAGE {
        string id PK
        string text
        string channelId FK
        string userId FK
    }
    REACTION {
        string id PK
        string emoji
        string messageId FK
        string userId FK
    }