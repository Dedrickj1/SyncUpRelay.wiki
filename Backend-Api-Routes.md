Server Routes

GET /api/servers: Fetches the complete list of all servers.

POST /api/servers: Creates a new server. (Triggers servers_updated event)

PUT /api/servers/:serverId: Updates a server's name. (Triggers servers_updated event)

DELETE /api/servers/:serverId: Deletes a server. (Triggers servers_updated event)

Channel Routes

GET /api/servers/:serverId/channels: Fetches channels for a specific server.

POST /api/servers/:serverId/channels: Creates a new channel in a server. (Triggers channels_updated event)

PUT /api/channels/:channelId: Updates a channel's name. (Triggers channels_updated event)

DELETE /api/channels/:channelId: Deletes a channel. (Triggers channels_updated event)

Message Routes

GET /api/channels/:channelId/messages: Fetches message history for a channel.

POST /api/channels/:channelId/messages: Creates a new message. (Triggers new_message event)

PUT /api/messages/:messageId: Updates a message's text. (Triggers message_updated event)

DELETE /api/messages/:messageId: Deletes a message. (Triggers message_deleted event)

Reaction Routes

POST /api/messages/:messageId/reactions: Adds a reaction to a message. (Triggers reaction_updated event)

DELETE /api/messages/:messageId/reactions: Removes the current user's reaction from a message. (Triggers reaction_updated event)