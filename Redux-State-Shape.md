Basic Structure

{
  "session": {},
  "servers": {},
  "channels": {},
  "messages": {},
  "ui": {}
}


session

Holds the currently authenticated user's information. This is critical for permissions and identifying the user.

"session": {
  "user": { "id": "user-1", "name": "Alice" }
}


servers

Contains all server-related data.

allServers: An object mapping every server's ID to its details. This is the main lookup table for servers.

"servers": {
  "allServers": {
    "server-1": { "id": "server-1", "name": "Project Alpha", "ownerId": "user-1" }
  }
}


channels

Contains all channel-related data, organized by the server they belong to.

byServer: An object where each key is a serverId. The value is another object containing the channels for that specific server.

"channels": {
  "byServer": {
    "server-1": {
      "channel-1": { "id": "channel-1", "name": "general" },
      "channel-2": { "id": "channel-2", "name": "dev-team" }
    }
  }
}


messages

Contains all message data, organized by the channel they belong to.

byChannel: An object where each key is a channelId. The value is another object containing the messages for that specific channel.

"messages": {
  "byChannel": {
    "channel-2": {
      "message-1": { "id": "message-1", "text": "Hello team!", "userId": "user-1" }
    }
  }
}


ui

Holds information about the application's UI state.

currentServerId: The ID of the server the user is currently viewing.

currentChannelId: The ID of the channel the user is currently viewing.

loading: An object to track loading states for different parts of the app (e.g., loading: { servers: true }).

errors: An object to hold any errors that need to be displayed to the user.

"ui": {
    "currentServerId": "server-1",
    "currentChannelId": "channel-2",
    "loading": { "messages": false },
    "errors": {}
}