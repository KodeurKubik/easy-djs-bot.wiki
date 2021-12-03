_This module is just simplifying the djs coding so discord.js is needed to code._


`Easy-DJS-Bot createCommand function`

##  How to create a command?

A command need a prefix, a name, a reply, permissions, and an action to do. Yes it is many thinks but it is very simple.

Example to code a simple !ping command

```js
const bot = require('easy-djs');

bot.setPrefix('!')
bot.setToken('PUT YOUR DISCORD BOT TOKEN HERE');

bot.setHelpCategory([
    {
        name: "🌀 Other",
        value: "All commands without category"
    },
    {
        name: "🚷 Admin",
        value: "Commands for Admins"
    }
])

bot.createCommad({
  name: 'ping',
  reply: 'Pong!',
  category: "🌀 Other",
  ping: true,
  description: "Ping the bot!",
  permissions: false,
  execute: false
}, true);
```

For the value ping, set to true to ping the user that used the command or set to false for just send a message in the channel.

You can create many commands BUT **_ALL COMMANDS NAME MUST BE UNIQUE_ and NO SPACE IN THE PREFIX OR THE COMMAND**!

At the end of your code, write this line of code to start the bot. A message will be printed in the console that the bot has been started.
```js
bot.waitForCommand()
```

## Customise Commands with Permissions

You can assign permissions to specific commands like this:
```js
bot.createCommad({
  name: 'ping',
  category: "🌀 Other",
  ping: true,
  description: "Ping the bot!",
  permissions: ['ADMINISTRATOR', 'MANAGE_GUILD'],
  execute: false
}, true);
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

## Play with the `pause()` and `unpause()` functions

The bot can be paused with the function
```js
bot.pause()
```

You can create commands that ignore the pause. Here is an example code to put before the `waitForCommand()` function
```js
bot.createCommand({
    name: "pause",
    reply: "The bot is now sleeping! Use the _!unpause_ command to unpause the bot",
    category: "🚷 Admin",
    ping: true,
    description: "Pause the bot.",
    permissions: ["ADMINISTRATOR"],
    execute: bot.pause
}, true);
bot.createCommand({
    name: "unpause",
    reply: "The bot is now unpaused!",
    category: "🚷 Admin",
    ping: true,
    description: "Unpause the bot.",
    permissions: ["ADMINISTRATOR"],
    execute: bot.unpause,
    ignorePause: true
}, true);
```
In the `execute: ...` field, you can put a function from the bot like the `pause()` function.
In the `createCommand()` function, the argument `ignorePause: ...` is not required (optional).
