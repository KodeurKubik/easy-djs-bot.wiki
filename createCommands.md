### This page talk about the Easy-DJS-Bot commands.

# _It is just simplifying the djs coding so discord.js is needed to code._


##  How to create a command?

A command need a prefix, a name, a reply, permissions, and an action to do. Yes it is many thinks but it is very simple.

Example to code a simple !ping command

```js
const bot = require('easy-djs');
const token = 'PUT YOUR DISCORD BOT TOKEN HERE';

bot.createCommad({
  prefix: '!',
  name: 'ping',
  reply: 'Pong!', // Set to false for no reponse
  ping: true,
  permissions: ['ADMINISTRATOR', 'MANAGE_GUILD', '...'], // For no permissions, just set permissions to False.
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
The value execute is not in this page but in another page: SOON...

You can create many commands BUT **_ALL COMMANDS NAME MUST BE UNIQUE_**!

At the end of your code, write this lign of code to start the bot. A message will be printed in the console that the bot has been started.
```js
bot.start(token)
```