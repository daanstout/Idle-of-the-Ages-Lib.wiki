#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.Skills](IdleOfTheAgesRuntime.Skills 'IdleOfTheAgesRuntime\.Skills')

## SkillService Class

A service that keeps track of all available skills\.

```csharp
public class SkillService : IdleOfTheAgesLib.Skills.ISkillService
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; SkillService

Implements [IdleOfTheAgesLib\.Skills\.ISkillService](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.skills.iskillservice 'IdleOfTheAgesLib\.Skills\.ISkillService')

| Constructors | |
| :--- | :--- |
| [SkillService\(IModLibrary\)](SkillService.SkillService(IModLibrary) 'IdleOfTheAgesRuntime\.Skills\.SkillService\.SkillService\(IdleOfTheAgesLib\.IModLibrary\)') | Initializes a new instance of the [SkillService](SkillService 'IdleOfTheAgesRuntime\.Skills\.SkillService') class\. |

| Properties | |
| :--- | :--- |
| [CurrentlyShowingSkill](SkillService.CurrentlyShowingSkill 'IdleOfTheAgesRuntime\.Skills\.SkillService\.CurrentlyShowingSkill') | Gets the skill that should be shown\. |

| Methods | |
| :--- | :--- |
| [ChangeShowingSkill\(string\)](SkillService.ChangeShowingSkill(string) 'IdleOfTheAgesRuntime\.Skills\.SkillService\.ChangeShowingSkill\(string\)') | Changes the skill that is being shown\. |
| [GetSkill&lt;TSkill&gt;\(string\)](SkillService.GetSkill_TSkill_(string) 'IdleOfTheAgesRuntime\.Skills\.SkillService\.GetSkill\<TSkill\>\(string\)') | Gets a skill implementation\. |
| [GetSkills\(\)](SkillService.GetSkills() 'IdleOfTheAgesRuntime\.Skills\.SkillService\.GetSkills\(\)') | Gets all skills currently registered in the game\. |
| [RegisterSkillData\(SkillData\)](SkillService.RegisterSkillData(SkillData) 'IdleOfTheAgesRuntime\.Skills\.SkillService\.RegisterSkillData\(IdleOfTheAgesLib\.Models\.ModJsonData\.SkillData\)') | Registers the skill data for a skill to the game\. |
| [RegisterSkillImplementation\(Type, string\)](SkillService.RegisterSkillImplementation#IdleOfTheAgesRuntime.Skills.SkillService.RegisterSkillImplementation(System.Type,string) 'IdleOfTheAgesRuntime\.Skills\.SkillService\.RegisterSkillImplementation\(System\.Type, string\)') | Registers the implementation for a skill to the game\. |
| [RegisterSkillImplementation&lt;TSkill&gt;\(string\)](SkillService.RegisterSkillImplementation#IdleOfTheAgesRuntime.Skills.SkillService.RegisterSkillImplementation_TSkill_(string) 'IdleOfTheAgesRuntime\.Skills\.SkillService\.RegisterSkillImplementation\<TSkill\>\(string\)') | Registers the implementation for a skill to the game\. |

| Events | |
| :--- | :--- |
| [CurrentlyShowingSkillChangedEvent](SkillService.CurrentlyShowingSkillChangedEvent 'IdleOfTheAgesRuntime\.Skills\.SkillService\.CurrentlyShowingSkillChangedEvent') | An event that is fired when the currently showing skill changes\. |
