# Command Skeleton
```js
module.exports = {
    name: '<name>',
    description: '<help>',
    aliases: ['<alias_1>', '<alias_2>'],
    args_needed: true,
    args_min_length: 2,
    usage: '<usage>',
    guild_only: true,
    dm_only: true,
    need_permission: ['<permission1>'],
    admin_only: true,
    nfsw: true,
    disabled: true,
    execute(message, args) {  // message = discord.js 'Message' object; args = given arguments as list
        // your lovely code to execute
    },
};
```