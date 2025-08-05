```mermaid
erDiagram
    USER {
        string id PK "User ID"
        string name
        string socketId
    }

    SERVER {
        string id PK "Server ID"
        string ownerId FK "Owner's User ID"
        string name
    }

    CHANNEL {
        string id PK "Channel ID"
        string serverId FK "Server ID"
        string ownerId FK "Owner's User ID"
        string name
    }

    MESSAGE {
        string id PK "Message ID"
        string channelId FK "Channel ID"
        string userId FK "Sender's User ID"
        string userName
        string text
        timestamp createdAt
        object reactions
    }

    USER ||--o{ SERVER : "Owns"
    USER ||--o{ CHANNEL : "Owns"
    USER ||--o{ MESSAGE : "Sends"
    SERVER ||--|{ CHANNEL : "Contains"
    CHANNEL ||--|{ MESSAGE : "Contains"