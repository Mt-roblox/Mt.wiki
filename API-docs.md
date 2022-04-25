Here you can find all about Mt objects and their composition

## Inheritance tree
- [MObject](https://github.com/MatusGuy/Mt/wiki/API-docs#mobject)
  - MRobloxInstance
  - MScreen
    - MWindowManager
  - MWidget
    - MWindow
  - MWindowResizeRegion

***
# MObject
This class is the base class for all Mt objects.

## Members
Strikethroughed members are deprecated
### Properties
|          Property         |                                                  Description                                                 |                             Associated function                            |
|:-------------------------:|:------------------------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
|      `Name="object"`      |                                                 Object name.                                                 |                           `SetName(string name)`                           |
| `ClassName="MObject"` |                                                 Object class.                                                |                                                                            |
|         `OBJID=0`         | A number used to identify the object, so that the internal code doesn't have to compare tables all the time. |                                                                            |
|        `Parent={}`        |                   Object parent. To set the parent to nothing, run `MObject:SetParent({})`.                  |                         `SetParent(MObject parent)`                        |
|       `Children={}`       |                               List of objects that have the object as a parent.                              |                                                                            |
|  ~~`BlockEvents=false`~~  |                                          Blocks events from firing.                                          | Just change the property directly (`MObject.BlockEvents =  true or false`) |

_**PROTIP:** Objects are just tables. To create a custom property, simply just run `MObject["propertyName"] = propertyValue`, and to call it run `MObject.propertyName`_

### Functions
|                Function                |                                Description                               |
|:--------------------------------------:|:------------------------------------------------------------------------:|
|         `Init(MObject parent)`         |                  Creates a new `MObject` and returns it.                 |
|       `FireEvent(Instance event)`      |         Fires an event applying the `MObject.BlockEvents` filter.        |
|               `Destroy()`              |                           Destroys the object.                           |
|              ~~`Clone()`~~             |                     Clones the object and returns it.                    |
|         `SetName(string name)`         |                          Changes `MObject.Name`.                         |
|       `SetParent(MObject parent)`      |                         Changes `MObject.Parent`.                        |
| ~~`FindFirstChild(string childName)`~~ | Finds first child with `childName` in `MObject.Children` and returns it. |
|            `PrintMembers()`            |  Used for testing, prints all properties', functions' and events' names. |

### Events
|    Event    |                   Description                   |
|:-----------:|:-----------------------------------------------:|
| `Destroyed` | Called right before running `MObject:Destroy()` |