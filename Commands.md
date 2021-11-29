_This module is just simplifying the djs coding so discord.js is needed to code._


`Easy-DJS-Bot createCommand function`

##  How to create a command?

A command need a prefix, a name, a reply, permissions, and an action to do. Yes it is many thinks but it is very simple.

Example to code a simple !ping command

```js
const bot = require('easy-djs');
const token = 'PUT YOUR DISCORD BOT TOKEN HERE';

bot.createCommad({
  prefix: '!',
  name: 'ping',
  reply: 'Pong!',
  ping: true,
  permissions: false,
  execute: false
});
```
The value for the prefix can be defined for all commands or just be a constant like this:

```js
const prefix = '!'

bot.createCommand({
  prefix: prefix
// The rest of the code...
```

For the value ping, set to true to ping the user that used the command or set to false for just send a message in the channel.

You can create many commands BUT **_ALL COMMANDS NAME MUST BE UNIQUE_**!

At the end of your code, write this line of code to start the bot. A message will be printed in the console that the bot has been started.
```js
bot.start(token)
```

## Customise Commands with Permissions

You can assign permissions to specific commands like this:
```js
bot.createCommad({
  prefix: '!',
  name: 'ping',
  reply: 'Pong!',
  ping: true,
  permissions: ['ADMINISTRATOR', 'MANAGE_GUILD'],
  execute: false
});
```
NOTE: All the permissions you can use here are here:
***
 * * `ADMINISTRATOR` (implicitly has *all* permissions, and bypasses all channel overwrites)
 * * `CREATE_INSTANT_INVITE` (create invitations to the guild)
 * * `KICK_MEMBERS`
 * * `BAN_MEMBERS`
 * * `MANAGE_CHANNELS` (edit and reorder channels)
 * * `MANAGE_GUILD` (edit the guild information, region, etc.)
 * * `ADD_REACTIONS` (add new reactions to messages)
 * * `PRIORITY_SPEAKER`
 * * `STREAM`
 * * `VIEW_CHANNEL`
 * * `SEND_MESSAGES`
 * * `SEND_TTS_MESSAGES`
 * * `MANAGE_MESSAGES` (delete messages and reactions)
 * * `EMBED_LINKS` (links posted will have a preview embedded)
 * * `ATTACH_FILES`
 * * `READ_MESSAGE_HISTORY` (view messages that were posted prior to opening Discord)
 * * `MENTION_EVERYONE`
 * * `USE_EXTERNAL_EMOJIS` (use emojis from different guilds)
 * * `CONNECT` (connect to a voice channel)
 * * `SPEAK` (speak in a voice channel)
 * * `MUTE_MEMBERS` (mute members across all voice channels)
 * * `DEAFEN_MEMBERS` (deafen members across all voice channels)
 * * `MOVE_MEMBERS` (move members between voice channels)
 * * `CHANGE_NICKNAME`
 * * `MANAGE_NICKNAMES` (change other members' nicknames)
 * * `MANAGE_ROLES`
 * * `MANAGE_WEBHOOKS`
 * * `MANAGE_EMOJIS`
***
