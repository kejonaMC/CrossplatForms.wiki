Configuration file for Bedrock Edition forms.

<big><pre>
\# Enable or disable all bedrock forms.
enable: \<boolean>
&nbsp;
\# Permission defaults to fallback to if not specified in a form.
global-permission-defaults:
&nbsp;&nbsp;[Limit](Limit): [Permission Default](https://github.com/ProjectG-Plugins/CrossplatForms/wiki/Shared-Configuration-Elements#permission-default)
&nbsp;&nbsp;...
&nbsp;
&nbsp;
forms:
&nbsp;&nbsp;<[Modal Form](modal-form), [Simple Form](simple-form), or [Custom Form](custom-form)>
&nbsp;&nbsp;...
</pre></big>