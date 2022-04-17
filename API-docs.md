Here you can find all about Mt objects and their composition

### Inheritance tree
- MObject
  - MRobloxInstance
  - MScreen
    - MWindowManager
  - MWidget
    - MWindow
    - MWindowResizeRegion


***
# MObject
This class is the base class for all Mt objects.

## Properties
Strikethroughed properties are deprecated
|          Property         |                                Description                                |                             Associated function                            |
|:-------------------------:|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
|      `Name="object"`      |                                Object name.                               |                           `SetName(string name)`                           |
| ~~`ClassName="MObject"`~~ |                               Object class.                               |                                                                            |
|        `Parent={}`        | Object parent. To set the parent to nothing, run `MObject:SetParent({})`. |                         `SetParent(MObject parent)`                        |
|       `Children={}`       |             List of objects that have the object as a parent.             |                                                                            |
| ~~`BlockEvents=false`~~   | Blocks events from firing.                                                | Just change the property directly (`MObject.BlockEvents =  true or false`) |