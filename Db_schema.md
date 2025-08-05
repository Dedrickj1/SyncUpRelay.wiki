Server
Stores information about a single server/community.

{
  "id": "string (Primary Key)",
  "name": "string",
  "ownerId": "string (Foreign Key to User.id)"
}

id: A unique identifier for the server.

name: The display name of the server.

ownerId: The ID of the user who created and owns the server.


Channel
Stores information about a single channel within a server.

{
  "id": "string (Primary Key)",
  "serverId": "string (Foreign Key to Server.id)",
  "name": "string",
  "ownerId": "string (Foreign Key to User.id)"
}

id: A unique identifier for the channel.

serverId: The ID of the server this channel belongs to.

name: The display name of the channel (e.g., "planning-meetings").

ownerId: The ID of the user who created the channel.

