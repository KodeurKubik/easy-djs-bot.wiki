`Easy-DJS-Bot setHelpCategory function`

##  How to create a Command-Category?

A command category is commands inside a group. This group is on the help command so the user can see the commands inside the group.

You cam create a group like this
```js
const bot = require('easy-djs-bot');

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

At the top, we have created the prefix and the token. Then, you defined all the Commands Group in an array.
The template for a group is like this:
```js
    {
        name: 'PUT A NAME HERE',
        value: "PUT A DESCRIPTION HERE"
    }
```
You create many groups BUT **_ALL GROUPS NAME MUST BE UNIQUE_**!

## Customise Groups with Global Permissions

You can assign permissions to specific group (and all commands inside) like this:
```js
bot.setHelpCategory([
    {
        name: "🌀 Other",
        value: "All commands without category",
        permissions: ['SEND_MESSAGE']
    }
])
```
The permissions you give to the groups are for all commands inside the group.
For example:
A command `ping` with a SEND_MESSAGE permission inside a group with the ADMINISTRATOR permission : **The user need to have SEND_MESSAGE permission OR ADMINISTRATOR permission**

NOTE: All the permissions you can use here are on [this page](https://github.com/TotoroGaming/easy-djs-bot/wiki/permissions)