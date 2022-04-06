Welcome to the CrossplatForms wiki! The basics are covered in the [README](https://github.com/ProjectG-Plugins/CrossplatForms#readme).


### Some important things to understand:

- Forms and menus are together referred to as interfaces.
- Lists and maps are are shown as the following:
```yml
# List
things:
  - "one"
  - "two"
  ...

# Map
things:
  snake: "cricket"
  bear: "fish"
  ...
```
Lists will typically always have the `...` appended to signify that the list can continue on with any amount of values.  
&nbsp;&nbsp;&nbsp;&nbsp;<u>Example:</u> Any amount of commands in the [`commands`](https://github.com/ProjectG-Plugins/CrossplatForms/wiki/Shared-Configuration-Elements#actions-available-on-all-server-types) Action.
 
Maps without `...` are just typical configuration sections with predefined and fixed keys.  
Maps with `...` mean they can continue on with any amount of values, unless there is some restriction on the type of the keys.  
&nbsp;&nbsp;&nbsp;&nbsp;<u>Example:</u> Any amount of [Bedrock Forms](https://github.com/ProjectG-Plugins/CrossplatForms/wiki/bedrock-forms.yml) as long as their keys are unique (similarly with any map).  
&nbsp;&nbsp;&nbsp;&nbsp;<u>Example:</u> Limited keys and values when specifying [permission defaults](https://github.com/ProjectG-Plugins/CrossplatForms/wiki/Common-Interface-Elements).  

# Configurations

All server types:
- [config.yml](config.yml)
- [bedrock-forms.yml](bedrock-forms.yml) (WIP)

Exclusive to Spigot:
- [access-items.yml](access-items.yml) (WIP)
- [java-menus.yml](java-menus.yml) (Future addition to BungeeCord and Velocity) (WIP)
