# MVP List

Harmony is a Discord clone that is meant to allow users to chat with friends privately or using invite only servers that hose multiple chat channels. 

## Hosting on Heroku

## New account creation/login & guest demo: (1.5 days)
    * Users can sign up/in/out. 
    * Demo login.
    * Cannot use app without logging in. 
    * Allows for temporary account creation without username/password. Account is purged from DB on exit.

## Servers(Guilds): (1.5 Days)
    * Users can create, join, and leave servers.
    * Owner of server can delete server. 

## Channels: (2 Days)
    * Owner can create channels in their server.
    * Users can access channels to view the associated chats.
    * Channels titles will be bolded if there are unread messages in the Chat.
    * Users can join exactly one voice channel at a time.

## Direct Messaging & Friends List: (2 Days)
    * Users can access to view the associated chats.
    * Users can close DMs to remove them from the list.
    * DMs will bubble up to the top based on the most recently used.

## Live Chat: (3 Days)
    * Messages will persist between sessions. 
    * Server will handle messages sent by users and distribute them to all subscribers. 

## Production README (0.5 Days)