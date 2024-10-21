#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.Skills](IdleOfTheAgesRuntime.Skills 'IdleOfTheAgesRuntime.Skills').[ActionLibrary](ActionLibrary 'IdleOfTheAgesRuntime.Skills.ActionLibrary')

## ActionLibrary.GetAllActionsForSkill(string) Method

Gets all the action elements for a specific skill.  
  
The action elements are sorted based on their [IdleOfTheAgesLib.Models.ModJsonData.ActionElement.RequiredLevel](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Models.ModJsonData.ActionElement.RequiredLevel 'IdleOfTheAgesLib.Models.ModJsonData.ActionElement.RequiredLevel') value, going from low to high.

```csharp
public System.Collections.Generic.IEnumerable<IdleOfTheAgesLib.Models.ModJsonData.ActionElement> GetAllActionsForSkill(string skillID);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.Skills.ActionLibrary.GetAllActionsForSkill(string).skillID'></a>

`skillID` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The skill to get the action elements for.

Implements [GetAllActionsForSkill(string)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Skills.IActionLibrary.GetAllActionsForSkill#IdleOfTheAgesLib_Skills_IActionLibrary_GetAllActionsForSkill_System_String_ 'IdleOfTheAgesLib.Skills.IActionLibrary.GetAllActionsForSkill(System.String)')

#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[IdleOfTheAgesLib.Models.ModJsonData.ActionElement](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Models.ModJsonData.ActionElement 'IdleOfTheAgesLib.Models.ModJsonData.ActionElement')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The action elements that have been registered for the specific skill.