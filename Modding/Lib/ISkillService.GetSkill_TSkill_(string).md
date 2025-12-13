#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Skills](IdleOfTheAgesLib.Skills 'IdleOfTheAgesLib\.Skills').[ISkillService](ISkillService 'IdleOfTheAgesLib\.Skills\.ISkillService')

## ISkillService\.GetSkill\<TSkill\>\(string\) Method

Gets a skill implementation\.

```csharp
IdleOfTheAgesLib.Result<TSkill> GetSkill<TSkill>(string skillID)
    where TSkill : IdleOfTheAgesLib.Skills.SkillImplementation;
```
#### Type parameters

<a name='IdleOfTheAgesLib.Skills.ISkillService.GetSkill_TSkill_(string).TSkill'></a>

`TSkill`

The type of the skill to get\.
#### Parameters

<a name='IdleOfTheAgesLib.Skills.ISkillService.GetSkill_TSkill_(string).skillID'></a>

`skillID` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the skill to get\.

#### Returns
[IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[TSkill](ISkillService.GetSkill_TSkill_(string)#IdleOfTheAgesLib.Skills.ISkillService.GetSkill_TSkill_(string).TSkill 'IdleOfTheAgesLib\.Skills\.ISkillService\.GetSkill\<TSkill\>\(string\)\.TSkill')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')  
The requested skill\.