Route: /

View: Homepage

Description: This is the default view for a user. It displays the server list on the left and a main content area.

Features Available:

View Servers: This will list all available servers.

Create Server: A user once logged in will be able to create their own server using the "Create Server" button.

Navigate to a server: User will be able to navigate and click on a server they wish to join.


Route: /servers/:serverId/channels/:channelId

View: ChannelView

Description: This is the main, fully-featured view of the application where all core interactions happen.

Features Available on this Route:

Update Manager:

Update Server (Must be owner).
Delete Server (Must be owner).

Channel Management:

View Channels in the selected server.

Create Channel (if server owner).

Update Channel (if channel owner).

Delete Channel (if channel owner).

Message Management:

View Messages in the selected channel.

Create Message.

Update Message (if message owner).

Delete Message (if message owner).

Reaction Management:

View Reactions on messages.

Add Reaction to any message.

Remove own Reaction from any message.