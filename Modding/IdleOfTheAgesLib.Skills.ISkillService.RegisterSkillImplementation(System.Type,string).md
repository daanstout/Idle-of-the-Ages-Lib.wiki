#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.Skills](IdleOfTheAgesLib.Skills.md 'IdleOfTheAgesLib.Skills').[ISkillService](IdleOfTheAgesLib.Skills.ISkillService.md 'IdleOfTheAgesLib.Skills.ISkillService')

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
[Result](IdleOfTheAgesLib.Result.md 'IdleOfTheAgesLib.Result')