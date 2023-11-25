#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.Skills](IdleOfTheAgesLib.Skills.md 'IdleOfTheAgesLib.Skills').[ISkillService](IdleOfTheAgesLib.Skills.ISkillService.md 'IdleOfTheAgesLib.Skills.ISkillService')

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
[Result](IdleOfTheAgesLib.Result.md 'IdleOfTheAgesLib.Result')