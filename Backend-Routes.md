# HTML

* 'GET /' - StaticPagesController

## API 

### Users
* 'GET api/users/' - Index of all users.
* 'GET api/users/:userID' - Single User
* 'POST api/users/' - Creates a new User for Registration

### Session
* 'GET api/session - Login
* 'DELETE api/session - Logout

### Guilds
* 'GET: api/guilds/' - Index of guilds.
* 'GET: api/guild/:guildID' - Single Guild
* 'POST: api/guilds/' - Creates a new Guild
* 'UPDATE: api/guilds/:guildID' - Updates guild info.
* 'DELETE: 'api/guilds/' - Delete guild from discord active server directory.

### Channels

* 'GET: api/channels/' - Index of Channels.
* 'GET: api/channels/:channelID' - Single Channel
* 'POST: api/channels/' - Creates a new channel.
* 'UPDATE: api/channels/:channelID' - Updates user info.
* 'DELETE: 'api/channels/channelID' - Delete guild from discord servers.

## Messages
* 'GET:     api/messages/' "Index of all  messages"
* 'GET:     api/messages/:messageID' "Index of all  messages"
* 'POST:    api/channels/' - Creates a new channel.
* 'UPDATE : api/channels/:channelID/:messageId' - Updates user info.
* 'DELETE: 'api/channels/channelID' - Delete guild from discord 

###InviteLinks
* 'GET: api/channels/' -  Index of Messages.
* 'GET: api/channels/``/' - Creates a new channel.
* 'DELETE: 'api/channels/channelID' - Delete channel; in guild list. 