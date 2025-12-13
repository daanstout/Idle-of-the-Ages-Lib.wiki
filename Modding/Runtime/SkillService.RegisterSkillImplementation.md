#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.Skills](IdleOfTheAgesRuntime.Skills 'IdleOfTheAgesRuntime\.Skills').[SkillService](SkillService 'IdleOfTheAgesRuntime\.Skills\.SkillService')

## SkillService\.RegisterSkillImplementation Method

| Overloads | |
| :--- | :--- |
| [RegisterSkillImplementation\(Type, string\)](SkillService.RegisterSkillImplementation#IdleOfTheAgesRuntime.Skills.SkillService.RegisterSkillImplementation(System.Type,string) 'IdleOfTheAgesRuntime\.Skills\.SkillService\.RegisterSkillImplementation\(System\.Type, string\)') | Registers the implementation for a skill to the game\. |
| [RegisterSkillImplementation&lt;TSkill&gt;\(string\)](SkillService.RegisterSkillImplementation#IdleOfTheAgesRuntime.Skills.SkillService.RegisterSkillImplementation_TSkill_(string) 'IdleOfTheAgesRuntime\.Skills\.SkillService\.RegisterSkillImplementation\<TSkill\>\(string\)') | Registers the implementation for a skill to the game\. |

<a name='IdleOfTheAgesRuntime.Skills.SkillService.RegisterSkillImplementation(System.Type,string)'></a>

## SkillService\.RegisterSkillImplementation\(Type, string\) Method

Registers the implementation for a skill to the game\.

```csharp
public IdleOfTheAgesLib.Result RegisterSkillImplementation(System.Type skillType, string skillID);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.Skills.SkillService.RegisterSkillImplementation(System.Type,string).skillType'></a>

`skillType` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The type of the skill to register\.

<a name='IdleOfTheAgesRuntime.Skills.SkillService.RegisterSkillImplementation(System.Type,string).skillID'></a>

`skillID` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the skill\.

Implements [RegisterSkillImplementation\(Type, string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.skills.iskillservice.registerskillimplementation#idleoftheageslib-skills-iskillservice-registerskillimplementation(system-type-system-string) 'IdleOfTheAgesLib\.Skills\.ISkillService\.RegisterSkillImplementation\(System\.Type,System\.String\)')

#### Returns
[IdleOfTheAgesLib\.Result](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result 'IdleOfTheAgesLib\.Result')  
A [IdleOfTheAgesLib\.Result](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result 'IdleOfTheAgesLib\.Result') object to check if the call was successful\.

<a name='IdleOfTheAgesRuntime.Skills.SkillService.RegisterSkillImplementation_TSkill_(string)'></a>

## SkillService\.RegisterSkillImplementation\<TSkill\>\(string\) Method

Registers the implementation for a skill to the game\.

```csharp
public IdleOfTheAgesLib.Result RegisterSkillImplementation<TSkill>(string skillID)
    where TSkill : IdleOfTheAgesLib.Skills.SkillImplementation;
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.Skills.SkillService.RegisterSkillImplementation_TSkill_(string).TSkill'></a>

`TSkill`

The type of the skill to register\.
#### Parameters

<a name='IdleOfTheAgesRuntime.Skills.SkillService.RegisterSkillImplementation_TSkill_(string).skillID'></a>

`skillID` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the skill\.

Implements [RegisterSkillImplementation&lt;TSkill&gt;\(string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.skills.iskillservice.registerskillimplementation--1#idleoftheageslib-skills-iskillservice-registerskillimplementation--1(system-string) 'IdleOfTheAgesLib\.Skills\.ISkillService\.RegisterSkillImplementation\`\`1\(System\.String\)')

#### Returns
[IdleOfTheAgesLib\.Result](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result 'IdleOfTheAgesLib\.Result')  
A [IdleOfTheAgesLib\.Result](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result 'IdleOfTheAgesLib\.Result') object to check if the call was successful\.