#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Skills](IdleOfTheAgesLib.Skills 'IdleOfTheAgesLib\.Skills').[IActionLibrary](IActionLibrary 'IdleOfTheAgesLib\.Skills\.IActionLibrary')

## IActionLibrary\.GetAllActionsForSkill\(string\) Method

Gets all the action elements for a specific skill\.

The action elements are sorted based on their [RequiredLevel](ActionElement.RequiredLevel 'IdleOfTheAgesLib\.Models\.ModJsonData\.ActionElement\.RequiredLevel') value, going from low to high.

```csharp
System.Collections.Generic.IEnumerable<IdleOfTheAgesLib.Models.ModJsonData.ActionElement> GetAllActionsForSkill(string skillID);
```
#### Parameters

<a name='IdleOfTheAgesLib.Skills.IActionLibrary.GetAllActionsForSkill(string).skillID'></a>

`skillID` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The skill to get the action elements for\.

#### Returns
[System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[ActionElement](ActionElement 'IdleOfTheAgesLib\.Models\.ModJsonData\.ActionElement')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')  
The action elements that have been registered for the specific skill\.