# Discord Input
Often commands require you to input a Discord entity, such as a user, role, channel, etc. These are all parsed centrally with the same rules.

## User (Member)
*Usually denoted as `user`*.
Users can be specified with:
- The user mention with or without nickname (`<@id>` or `<@!id>`)
- The user ID
- The user name and discriminator (`name#discriminator`)
Please note that it is not possible to get a user just by username/nickname.

## Channel (Text)
*Usually denoted as `channel`*.
Channels can be specified with:
- The channel mention (`<#id>`)
- The channel name
Please note that if there are multiple channels with the same name, the first one will be used.

## Role
*Usually denoted as `role`*.
Roles can be specified with:
- The role mention (`<@&id>`)
- The role name
Please note that if there are multiple roles with the same name, the first one will be used.