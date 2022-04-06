The main configuration file. Possible values:

<big><pre>
commands:
&nbsp;&nbsp;[Commands](#different-command-types)
&nbsp;
\# Allows new commands to be registered with the REGISTER method after server startup, during a config reload.
\# Even with this disabled, the platform, permission, and actions of existing commands can still be updated.
unsafe-command-registration: false
&nbsp;
\# Toggle debug logging
enable-debug: false
</pre></big>

# Different command types
All command types share a common `method` key in common, defining what type of command it is.

## Register:
Registers a command with the server. Tab completion will work.  
New commands can only be registered during a reload if `unsafe-command-registration` is enabled (may vary depending on the platform).  
**Required values:** `method`, `command`  
<big><pre>
\<command identifier>:
&nbsp;&nbsp;method: register
&nbsp;&nbsp;command: <literal command, no slash included>
&nbsp;&nbsp;platform: [Platform](Common-Configuration-Elements#Platform)
&nbsp;&nbsp;actions:
&nbsp;&nbsp;&nbsp;&nbsp;[Actions](Common-Configuration-Elements#Actions)
&nbsp;&nbsp;bedrock-actions:
&nbsp;&nbsp;&nbsp;&nbsp;[Actions](Common-Configuration-Elements#Actions)
&nbsp;&nbsp;java-actions:
&nbsp;&nbsp;&nbsp;&nbsp;[Actions](Common-Configuration-Elements#Actions)
</pre></big>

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
&nbsp;&nbsp;platform: [Platform](Common-Configuration-Elements#Platform)
&nbsp;&nbsp;actions:
&nbsp;&nbsp;&nbsp;&nbsp;[Actions](Common-Configuration-Elements#Actions)
&nbsp;&nbsp;bedrock-actions:
&nbsp;&nbsp;&nbsp;&nbsp;[Actions](Common-Configuration-Elements#Actions)
&nbsp;&nbsp;java-actions:
&nbsp;&nbsp;&nbsp;&nbsp;[Actions](Common-Configuration-Elements#Actions)
</pre></big>

## Intercept Cancel
The same as Intercept Pass, but the command is cancelled. The method value is `method: intercept_cancel`



