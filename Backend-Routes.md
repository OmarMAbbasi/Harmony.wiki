# HTML

-    `GET / - StaticPagesController#root)`

## API

### users

-    `GET api/users/:userID` - Single User
-    `POST api/users/` - Creates a new User for Registration

### session

-    `GET api/session` - Login
-    `DELETE api/session` - Logout

### guilds

-    `GET: api/guilds/:guildID` - Single Guild
-    `POST: api/guilds/` - Creates a new Guild
-    `UPDATE: api/guilds/:guildID` - Updates guild info.
-    `DELETE: api/guilds/` - Delete guild from discord active server directory.

### channels

-    `GET: api/channels/:channelID` - Single Channel
-    `POST: api/channels/` - Creates a new channel.
-    `UPDATE: api/channels/:channelID` - Updates user info.
-    `DELETE: api/channels/channelID` - Delete channel from discord servers.

## messages

-    `POST: api/messages/` - Creates a new message.
-    `UPDATE: api/messages/:messageID` - Update message body.
-    `DELETE: api/messages/:messageID` - Delete message from channel

## invite_links

-    `POST: api/inviteLinks/` - Creates a new InviteLink 
-    `GET: api/inviteLinks/:LinkID` - Gets an invite link
