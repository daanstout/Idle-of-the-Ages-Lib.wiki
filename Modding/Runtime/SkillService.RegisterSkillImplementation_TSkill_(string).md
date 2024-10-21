#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.Skills](IdleOfTheAgesRuntime.Skills 'IdleOfTheAgesRuntime.Skills').[SkillService](SkillService 'IdleOfTheAgesRuntime.Skills.SkillService')

## SkillService.RegisterSkillImplementation<TSkill>(string) Method

Registers the implementation for a skill to the game.

```csharp
public IdleOfTheAgesLib.Result RegisterSkillImplementation<TSkill>(string skillID)
    where TSkill : IdleOfTheAgesLib.Skills.SkillImplementation;
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.Skills.SkillService.RegisterSkillImplementation_TSkill_(string).TSkill'></a>

`TSkill`

The type of the skill to register.
#### Parameters

<a name='IdleOfTheAgesRuntime.Skills.SkillService.RegisterSkillImplementation_TSkill_(string).skillID'></a>

`skillID` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The ID of the skill.

Implements [RegisterSkillImplementation&lt;TSkill&gt;(string)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation--1#IdleOfTheAgesLib_Skills_ISkillService_RegisterSkillImplementation__1_System_String_ 'IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation``1(System.String)')

#### Returns
[IdleOfTheAgesLib.Result](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result 'IdleOfTheAgesLib.Result')  
A [IdleOfTheAgesLib.Result](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result 'IdleOfTheAgesLib.Result') object to check if the call was successful.