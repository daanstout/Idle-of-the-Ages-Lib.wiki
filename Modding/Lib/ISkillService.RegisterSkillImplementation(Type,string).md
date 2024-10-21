#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.Skills](IdleOfTheAgesLib.Skills 'IdleOfTheAgesLib.Skills').[ISkillService](ISkillService 'IdleOfTheAgesLib.Skills.ISkillService')

## ISkillService.RegisterSkillImplementation(Type, string) Method

Registers the implementation for a skill to the game.

```csharp
IdleOfTheAgesLib.Result RegisterSkillImplementation(System.Type skillType, string skillID);
```
#### Parameters

<a name='IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation(System.Type,string).skillType'></a>

`skillType` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type of the skill to register.

<a name='IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation(System.Type,string).skillID'></a>

`skillID` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The ID of the skill.

#### Returns
[Result](Result 'IdleOfTheAgesLib.Result')  
A [Result](Result 'IdleOfTheAgesLib.Result') object to check if the call was successful.