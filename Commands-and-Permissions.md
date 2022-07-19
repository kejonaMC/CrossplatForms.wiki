

#### The root command and permission prefixes are slightly different on each platform. The root command can be changed by setting `root-command` in [[config.yml|config.yml]].   
Default root commands:
- Spigot: `forms`
- BungeeCord: `formsb`
- Velocity: `formsv`

Permissions prefixes:
- Spigot: `crossplatforms`
- Velocity: `crossplatformsvelocity`
- BungeeCord: `crossplatformsbungeecord`

The following information was created with the Spigot root command and permission prefix, but can be easily adapted for other platforms:

## Commands

|Command|Permission|Description|
|---|---|---|
|forms|crossplatforms.command.base|Access to the root command|
|forms help|crossplatforms.command.help|See commands you have permission to run|
|forms list|crossplatforms.command.list|See forms and menus you have permission to open with the open command|
|forms open <form>|crossplatforms.command.open|Open a form or menu|
|forms send <player> <form>|crossplatforms.command.send|Make another player open a form or menu|
|forms give <access item>|crossplatforms.command.give|Give an access item to yourself|
|forms give <access item> <player>|crossplatforms.command.give.others|Give an access item to another player|
|forms identify <player>|crossplatforms.command.identify|Determine if a player is from Bedrock Edition|
|forms version|crossplatforms.command.version|See version information|
|forms reload|crossplatforms.command.reload|Reload the configuration|

## Forms
|Permission|Description|
|---|---|
|crossplatforms.command.base|Access to the root command|


## Menus
|Permission|Description|
|---|---|
|crossplatforms.command.base|Access to the root command|


## Access Items
\<identifier> is the identifier of the access item.

|Permission|Description|
|---|---|
|crossplatforms.item.\<identifier>.possess|Have and receive the item in your inventory|
|crossplatforms.item.\<identifier>.event|Get the item from its defined events|
|crossplatforms.item.\<identifier>.command|Give yourself or others the item with the give command|
|crossplatforms.item.\<identifier>.drop|Drop the item from your inventory|
|crossplatforms.item.\<identifier>.preserve|Stop the item from being automatically destroyed when it is dropped|
|crossplatforms.item.\<identifier>.move|Move the item within your inventory and to other inventories|
