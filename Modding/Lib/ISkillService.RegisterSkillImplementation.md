#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Skills](IdleOfTheAgesLib.Skills 'IdleOfTheAgesLib\.Skills').[ISkillService](ISkillService 'IdleOfTheAgesLib\.Skills\.ISkillService')

## ISkillService\.RegisterSkillImplementation Method

| Overloads | |
| :--- | :--- |
| [RegisterSkillImplementation\(Type, string\)](ISkillService.RegisterSkillImplementation#IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation(System.Type,string) 'IdleOfTheAgesLib\.Skills\.ISkillService\.RegisterSkillImplementation\(System\.Type, string\)') | Registers the implementation for a skill to the game\. |
| [RegisterSkillImplementation&lt;TSkill&gt;\(string\)](ISkillService.RegisterSkillImplementation#IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation_TSkill_(string) 'IdleOfTheAgesLib\.Skills\.ISkillService\.RegisterSkillImplementation\<TSkill\>\(string\)') | Registers the implementation for a skill to the game\. |

<a name='IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation(System.Type,string)'></a>

## ISkillService\.RegisterSkillImplementation\(Type, string\) Method

Registers the implementation for a skill to the game\.

```csharp
IdleOfTheAgesLib.Result RegisterSkillImplementation(System.Type skillType, string skillID);
```
#### Parameters

<a name='IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation(System.Type,string).skillType'></a>

`skillType` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The type of the skill to register\.

<a name='IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation(System.Type,string).skillID'></a>

`skillID` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the skill\.

#### Returns
[Result](Result 'IdleOfTheAgesLib\.Result')  
A [Result](Result 'IdleOfTheAgesLib\.Result') object to check if the call was successful\.

<a name='IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation_TSkill_(string)'></a>

## ISkillService\.RegisterSkillImplementation\<TSkill\>\(string\) Method

Registers the implementation for a skill to the game\.

```csharp
IdleOfTheAgesLib.Result RegisterSkillImplementation<TSkill>(string skillID)
    where TSkill : IdleOfTheAgesLib.Skills.SkillImplementation;
```
#### Type parameters

<a name='IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation_TSkill_(string).TSkill'></a>

`TSkill`

The type of the skill to register\.
#### Parameters

<a name='IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation_TSkill_(string).skillID'></a>

`skillID` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the skill\.

#### Returns
[Result](Result 'IdleOfTheAgesLib\.Result')  
A [Result](Result 'IdleOfTheAgesLib\.Result') object to check if the call was successful\.