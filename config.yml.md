The main configuration file. Possible values:

<big><pre>
commands:
&nbsp;&nbsp;[Commands](#different-command-types)
&nbsp;
\# Sets the root command
root-command: \<platform dependent>
&nbsp;
\# Allows new commands to be registered with the REGISTER method after server startup, during a config reload.
\# Even with this disabled, the platform, permission, and actions of existing commands can still be updated.
unsafe-command-registration: false
&nbsp;
\# Toggle debug logging
enable-debug: false
</pre></big>

# Different command types
All command types share a common `method` key in common, defining what type of command it is. If a permission is not specified, all players may use the command. 

## Register:
Registers a command with the server. Tab completion will work.  
New commands can only be registered during a reload if `unsafe-command-registration` is enabled (may vary depending on the platform).  
**Required values:** `method`, `command`  
<big><pre>
\<command identifier>:
&nbsp;&nbsp;method: register
&nbsp;&nbsp;command: <literal command, no slash included>
&nbsp;&nbsp;platform: [Platform](shared-configuration-members#platform)
&nbsp;&nbsp;permission: \<permission node>
&nbsp;&nbsp;actions:
&nbsp;&nbsp;&nbsp;&nbsp;[Actions](shared-configuration-members#actions)
&nbsp;&nbsp;bedrock-actions:
&nbsp;&nbsp;&nbsp;&nbsp;[Actions](shared-configuration-members#actions)
&nbsp;&nbsp;java-actions:
&nbsp;&nbsp;&nbsp;&nbsp;[Actions](shared-configuration-members#actions)
</pre></big>

If `permission` is not defined, then it will be `crossplatforms.shortcut.<command identifier>`.  
If using BungeeCord or Velocity, the permission prefix will be different. See [Commands and Permissions](Commands-and-Permissions) for more info.

## Intercept Pass:
Intercepts commands run by the player, before actual command handling is performed. The command is not cancelled. If a real command on the server doesn't exist with the same syntax, tab completion will not exist.   
**Required values:**  
- `method`  
- Only one of `exact` or `pattern`. Placeholders not supported.

<big><pre>
\<command-identifier>:
&nbsp;&nbsp;method: intercept_pass
&nbsp;&nbsp;exact: \<A string that the executed command must equal exactly>
&nbsp;&nbsp;pattern: <A [Regex](https://regex101.com/) expression that the executed command must match>
&nbsp;&nbsp;platform: [Platform](shared-configuration-members#platform)
&nbsp;&nbsp;permission: \<permission node>
&nbsp;&nbsp;actions:
&nbsp;&nbsp;&nbsp;&nbsp;[Actions](shared-configuration-members#actions)
&nbsp;&nbsp;bedrock-actions:
&nbsp;&nbsp;&nbsp;&nbsp;[Actions](shared-configuration-members#actions)
&nbsp;&nbsp;java-actions:
&nbsp;&nbsp;&nbsp;&nbsp;[Actions](shared-configuration-members#actions)
</pre></big>
If a player does not have permission for the command, the command will simply not be intercepted. The player will not receive a message.

## Intercept Cancel
The same as Intercept Pass, but the command is cancelled. The method value is `method: intercept_cancel`



