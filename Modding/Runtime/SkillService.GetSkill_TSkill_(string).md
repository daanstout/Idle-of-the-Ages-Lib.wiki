#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.Skills](IdleOfTheAgesRuntime.Skills 'IdleOfTheAgesRuntime\.Skills').[SkillService](SkillService 'IdleOfTheAgesRuntime\.Skills\.SkillService')

## SkillService\.GetSkill\<TSkill\>\(string\) Method

Gets a skill implementation\.

```csharp
public IdleOfTheAgesLib.Result<TSkill> GetSkill<TSkill>(string skillID)
    where TSkill : IdleOfTheAgesLib.Skills.SkillImplementation;
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.Skills.SkillService.GetSkill_TSkill_(string).TSkill'></a>

`TSkill`

The type of the skill to get\.
#### Parameters

<a name='IdleOfTheAgesRuntime.Skills.SkillService.GetSkill_TSkill_(string).skillID'></a>

`skillID` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the skill to get\.

Implements [GetSkill&lt;TSkill&gt;\(string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.skills.iskillservice.getskill--1#idleoftheageslib-skills-iskillservice-getskill--1(system-string) 'IdleOfTheAgesLib\.Skills\.ISkillService\.GetSkill\`\`1\(System\.String\)')

#### Returns
[IdleOfTheAgesLib\.Result&lt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')[TSkill](SkillService.GetSkill_TSkill_(string)#IdleOfTheAgesRuntime.Skills.SkillService.GetSkill_TSkill_(string).TSkill 'IdleOfTheAgesRuntime\.Skills\.SkillService\.GetSkill\<TSkill\>\(string\)\.TSkill')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')  
The requested skill\.