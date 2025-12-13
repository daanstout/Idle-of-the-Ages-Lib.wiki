#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Skills](IdleOfTheAgesLib.Skills 'IdleOfTheAgesLib\.Skills')

## IActionLibrary Interface

A library to hold the actions available\.

```csharp
public interface IActionLibrary
```

| Methods | |
| :--- | :--- |
| [GetAllActionsForSkill\(string\)](IActionLibrary.GetAllActionsForSkill(string) 'IdleOfTheAgesLib\.Skills\.IActionLibrary\.GetAllActionsForSkill\(string\)') | Gets all the action elements for a specific skill\.   The action elements are sorted based on their [RequiredLevel](ActionElement.RequiredLevel 'IdleOfTheAgesLib\.Models\.ModJsonData\.ActionElement\.RequiredLevel') value, going from low to high. |
| [RegisterAction\(ActionData\)](IActionLibrary.RegisterAction(ActionData) 'IdleOfTheAgesLib\.Skills\.IActionLibrary\.RegisterAction\(IdleOfTheAgesLib\.Models\.ModJsonData\.ActionData\)') | Registers actions to the library\. |
