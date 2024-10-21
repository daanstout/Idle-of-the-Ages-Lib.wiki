#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.Skills](IdleOfTheAgesLib.Skills 'IdleOfTheAgesLib.Skills').[ISkillService](ISkillService 'IdleOfTheAgesLib.Skills.ISkillService')

## ISkillService.RegisterSkillImplementation<TSkill>(string) Method

Registers the implementation for a skill to the game.

```csharp
IdleOfTheAgesLib.Result RegisterSkillImplementation<TSkill>(string skillID)
    where TSkill : IdleOfTheAgesLib.Skills.SkillImplementation;
```
#### Type parameters

<a name='IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation_TSkill_(string).TSkill'></a>

`TSkill`

The type of the skill to register.
#### Parameters

<a name='IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation_TSkill_(string).skillID'></a>

`skillID` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The ID of the skill.

#### Returns
[Result](Result 'IdleOfTheAgesLib.Result')  
A [Result](Result 'IdleOfTheAgesLib.Result') object to check if the call was successful.