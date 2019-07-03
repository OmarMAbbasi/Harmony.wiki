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

-    `GET: api/guilds/:guild_id` - Single Guild
-    `POST: api/guilds/` - Creates a new Guild
-    `UPDATE: api/guilds/:guild_id` - Updates guild info.
-    `DELETE: api/guilds/` - Delete guild from discord active server directory.

### channels

-    `GET: api/channels/:channel_id` - Single Channel
-    `POST: api/channels/` - Creates a new channel.
-    `UPDATE: api/channels/:channel_id` - Updates user info.
-    `DELETE: api/channels/channel_id` - Delete channel from discord servers.

## messages

-    `POST: api/messages/` - Creates a new message.
-    `UPDATE: api/messages/:message_id` - Update message body.
-    `DELETE: api/messages/:message_id` - Delete message from channel

## invite_links

-    `POST: api/invite_links/` - Creates a new InviteLink 
-    `GET: api/invite_links/:link_id` - Gets an invite link
