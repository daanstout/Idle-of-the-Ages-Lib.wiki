#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Skills](IdleOfTheAgesLib.Skills 'IdleOfTheAgesLib\.Skills')

## ISkillService Interface

A service that keeps track of all available skills\.

```csharp
public interface ISkillService
```

| Properties | |
| :--- | :--- |
| [CurrentlyShowingSkill](ISkillService.CurrentlyShowingSkill 'IdleOfTheAgesLib\.Skills\.ISkillService\.CurrentlyShowingSkill') | Gets the skill that should be shown\. |

| Methods | |
| :--- | :--- |
| [ChangeShowingSkill\(string\)](ISkillService.ChangeShowingSkill(string) 'IdleOfTheAgesLib\.Skills\.ISkillService\.ChangeShowingSkill\(string\)') | Changes the skill that is being shown\. |
| [GetSkill&lt;TSkill&gt;\(string\)](ISkillService.GetSkill_TSkill_(string) 'IdleOfTheAgesLib\.Skills\.ISkillService\.GetSkill\<TSkill\>\(string\)') | Gets a skill implementation\. |
| [GetSkills\(\)](ISkillService.GetSkills() 'IdleOfTheAgesLib\.Skills\.ISkillService\.GetSkills\(\)') | Gets all skills currently registered in the game\. |
| [RegisterSkillData\(SkillData\)](ISkillService.RegisterSkillData(SkillData) 'IdleOfTheAgesLib\.Skills\.ISkillService\.RegisterSkillData\(IdleOfTheAgesLib\.Models\.ModJsonData\.SkillData\)') | Registers the skill data for a skill to the game\. |
| [RegisterSkillImplementation\(Type, string\)](ISkillService.RegisterSkillImplementation#IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation(System.Type,string) 'IdleOfTheAgesLib\.Skills\.ISkillService\.RegisterSkillImplementation\(System\.Type, string\)') | Registers the implementation for a skill to the game\. |
| [RegisterSkillImplementation&lt;TSkill&gt;\(string\)](ISkillService.RegisterSkillImplementation#IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation_TSkill_(string) 'IdleOfTheAgesLib\.Skills\.ISkillService\.RegisterSkillImplementation\<TSkill\>\(string\)') | Registers the implementation for a skill to the game\. |

| Events | |
| :--- | :--- |
| [CurrentlyShowingSkillChangedEvent](ISkillService.CurrentlyShowingSkillChangedEvent 'IdleOfTheAgesLib\.Skills\.ISkillService\.CurrentlyShowingSkillChangedEvent') | An event that is fired when the currently showing skill changes\. |
