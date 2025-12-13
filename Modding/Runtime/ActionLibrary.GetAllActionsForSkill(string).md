#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.Skills](IdleOfTheAgesRuntime.Skills 'IdleOfTheAgesRuntime\.Skills').[ActionLibrary](ActionLibrary 'IdleOfTheAgesRuntime\.Skills\.ActionLibrary')

## ActionLibrary\.GetAllActionsForSkill\(string\) Method

Gets all the action elements for a specific skill\.

The action elements are sorted based on their [IdleOfTheAgesLib\.Models\.ModJsonData\.ActionElement\.RequiredLevel](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.models.modjsondata.actionelement.requiredlevel 'IdleOfTheAgesLib\.Models\.ModJsonData\.ActionElement\.RequiredLevel') value, going from low to high.

```csharp
public System.Collections.Generic.IEnumerable<IdleOfTheAgesLib.Models.ModJsonData.ActionElement> GetAllActionsForSkill(string skillID);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.Skills.ActionLibrary.GetAllActionsForSkill(string).skillID'></a>

`skillID` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The skill to get the action elements for\.

Implements [GetAllActionsForSkill\(string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.skills.iactionlibrary.getallactionsforskill#idleoftheageslib-skills-iactionlibrary-getallactionsforskill(system-string) 'IdleOfTheAgesLib\.Skills\.IActionLibrary\.GetAllActionsForSkill\(System\.String\)')

#### Returns
[System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[IdleOfTheAgesLib\.Models\.ModJsonData\.ActionElement](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.models.modjsondata.actionelement 'IdleOfTheAgesLib\.Models\.ModJsonData\.ActionElement')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')  
The action elements that have been registered for the specific skill\.