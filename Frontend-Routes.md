# Frontend Routes

-    `Root`
     -    `App`
          -    `Main`

Harmony does not have a nav bar or a footer. It utilizes a single large container to hold the entire interface.

The main app will be broken down into four smaller components that will manage the overall state of the page.

Three of these four will be sit adjacent to each-other on the screen horizontally and will never unmount. Depending on the #/:url each component will utilize conditional logic to render one of two different presentational components.

-    Auth: Will mount SIdebar, Channels, and View on successful
     -    `/login/` Login
     -    `/register/` Register

*    SIdebar: Index of all "Guilds" you are a member of. Top button will mount
     "Home" and associated containers. Otherwise will mount up appropriate Guild and associated containers.
     Always Active.

     -    `/home/`
          -    Home
          -    Mounts and renders "FriendList" in "ViewContainer" as well as "DMList"
               in the " ChannelsContainer".
     -    `/guild/:guildId/`
          -    Guild
          -    Renders "channelIndex" in "ChannelsContainer" associated with the guildId and the text "Chat" associated with the topmost public "ChannelItem" insIde the "ViewContainer"
     -    `/:inviteId/`
          -    Routes to guildId associated with the link object if invite is valId, otherwise will render an error page.

*    Channels: Routes to either DMList or ChannelIndex.

     -    `/home/:chatIChannelId`
          -    DMList
          -    Renders "DMList". Will always be active as long as `/home/` in the URL.
     -    `/guild/:guildId/:chatIChannelId`
          -    ChannelIndex
          -    Renders. "ChannelIndex associated with the "guildId" as well as the
               "Chat" associated with the channel. Defaults to topmost public ChannelItem.

*    View: Routes to either FriendList or Chat Mount
     -    `FriendList`
          -    functional component called from View that will render all FriendListItems
               associated with the current user
     -    `Chat`
          -    A functional component called by View that will render all Messages
               associated with the chat. Each message will be stored inside its own
               component.
