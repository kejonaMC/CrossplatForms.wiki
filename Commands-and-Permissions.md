The root command and permission prefixes are slightly different on each platform. The root command can be changed by setting `root-command` in [[config.yml|config.yml]]. 
Default root commands:
- Spigot: `forms`
- BungeeCord: `formsb`
- Velocity: `formsv`

Permissions prefixes:
- Spigot: `crossplatforms`
- Velocity: `crossplatformsvelocity`
- BungeeCord: `crossplatformsbungeecord`

The following uses the defaults for Spigot but can be easily adapted to other platforms:

|Command|Permission|Description|
|---|---|---|
|forms|crossplatforms.command.base|Access to the root command|
|forms|crossplatforms.command.||
|forms|crossplatforms.command.||
|forms|crossplatforms.command.||
|forms|crossplatforms.command.||