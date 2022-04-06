These are configuration elements that are shared among every interface type. Interfaces refer to both Bedrock Edition forms and Java Edition inventory menus.  


<big><pre>
\<interface identifier>:
&nbsp;&nbsp;title: \<displayed title>
&nbsp;
&nbsp;&nbsp;# Default permissions to assign every limit. 
&nbsp;&nbsp;# Any values unspecified fall back to the global-permission-defaults of the given config.
&nbsp;&nbsp;permission-defaults:
&nbsp;&nbsp;&nbsp;&nbsp;[Limit](Limit): [Permission Default](https://github.com/ProjectG-Plugins/CrossplatForms/wiki/Shared-Configuration-Elements#permission-default)
&nbsp;&nbsp;&nbsp;&nbsp;...
</pre></big>
See `global-permission-defaults` in [bedrock-forms.yml](bedrock-forms.yml) and [java-menus.yml](java-menus.yml)

# Limit
A limit is something that restricts or allows the usage of a form or menu (interface). Possible values:  
`use`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission to use the specific interface  
`command` Permission to open the specific interface using the open command.  