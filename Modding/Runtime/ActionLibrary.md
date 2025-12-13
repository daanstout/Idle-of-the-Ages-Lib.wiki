#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.Skills](IdleOfTheAgesRuntime.Skills 'IdleOfTheAgesRuntime\.Skills')

## ActionLibrary Class

A library to hold the actions available\.

```csharp
public class ActionLibrary : IdleOfTheAgesLib.Skills.IActionLibrary
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; ActionLibrary

Implements [IdleOfTheAgesLib\.Skills\.IActionLibrary](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.skills.iactionlibrary 'IdleOfTheAgesLib\.Skills\.IActionLibrary')

| Methods | |
| :--- | :--- |
| [GetAllActionsForSkill\(string\)](ActionLibrary.GetAllActionsForSkill(string) 'IdleOfTheAgesRuntime\.Skills\.ActionLibrary\.GetAllActionsForSkill\(string\)') | Gets all the action elements for a specific skill\.   The action elements are sorted based on their [IdleOfTheAgesLib\.Models\.ModJsonData\.ActionElement\.RequiredLevel](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.models.modjsondata.actionelement.requiredlevel 'IdleOfTheAgesLib\.Models\.ModJsonData\.ActionElement\.RequiredLevel') value, going from low to high. |
| [RegisterAction\(ActionData\)](ActionLibrary.RegisterAction(ActionData) 'IdleOfTheAgesRuntime\.Skills\.ActionLibrary\.RegisterAction\(IdleOfTheAgesLib\.Models\.ModJsonData\.ActionData\)') | Registers actions to the library\. |
