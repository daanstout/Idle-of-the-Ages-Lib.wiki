#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.Skills](IdleOfTheAgesRuntime.Skills 'IdleOfTheAgesRuntime.Skills').[SkillService](SkillService 'IdleOfTheAgesRuntime.Skills.SkillService')

## SkillService.GetSkill<TSkill>(string) Method

Gets a skill implementation.

```csharp
public IdleOfTheAgesLib.Result<TSkill> GetSkill<TSkill>(string skillID)
    where TSkill : IdleOfTheAgesLib.Skills.SkillImplementation;
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.Skills.SkillService.GetSkill_TSkill_(string).TSkill'></a>

`TSkill`

The type of the skill to get.
#### Parameters

<a name='IdleOfTheAgesRuntime.Skills.SkillService.GetSkill_TSkill_(string).skillID'></a>

`skillID` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The ID of the skill to get.

Implements [GetSkill&lt;TSkill&gt;(string)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Skills.ISkillService.GetSkill--1#IdleOfTheAgesLib_Skills_ISkillService_GetSkill__1_System_String_ 'IdleOfTheAgesLib.Skills.ISkillService.GetSkill``1(System.String)')

#### Returns
[IdleOfTheAgesLib.Result&lt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')[TSkill](SkillService.GetSkill_TSkill_(string)#IdleOfTheAgesRuntime.Skills.SkillService.GetSkill_TSkill_(string).TSkill 'IdleOfTheAgesRuntime.Skills.SkillService.GetSkill<TSkill>(string).TSkill')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')  
The requested skill.