#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.Skills](IdleOfTheAgesLib.Skills.md 'IdleOfTheAgesLib.Skills')

## ISkillService Interface

A service that keeps track of all available skills.

```csharp
public interface ISkillService
```

| Properties | |
| :--- | :--- |
| [CurrentlyShowingSkill](IdleOfTheAgesLib.Skills.ISkillService.CurrentlyShowingSkill.md 'IdleOfTheAgesLib.Skills.ISkillService.CurrentlyShowingSkill') | The skill that should be shown. |

| Methods | |
| :--- | :--- |
| [ChangeShowingSkill(string)](IdleOfTheAgesLib.Skills.ISkillService.ChangeShowingSkill(string).md 'IdleOfTheAgesLib.Skills.ISkillService.ChangeShowingSkill(string)') | Changes the skill that is being shown. |
| [GetSkills()](IdleOfTheAgesLib.Skills.ISkillService.GetSkills().md 'IdleOfTheAgesLib.Skills.ISkillService.GetSkills()') | Gets all skills currently registered in the game. |
| [RegisterSkillData(SkillData)](IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillData(IdleOfTheAgesLib.Models.ModJsonData.SkillData).md 'IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillData(IdleOfTheAgesLib.Models.ModJsonData.SkillData)') | Registers the skill data for a skill to the game. |
| [RegisterSkillImplementation(Type, string)](IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation(System.Type,string).md 'IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation(System.Type, string)') | Registers the implementation for a skill to the game. |
| [RegisterSkillImplementation&lt;TSkill&gt;(string)](IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation_TSkill_(string).md 'IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation<TSkill>(string)') | Registers the implementation for a skill to the game. |

| Events | |
| :--- | :--- |
| [CurrentlyShowingSkillChangedEvent](IdleOfTheAgesLib.Skills.ISkillService.CurrentlyShowingSkillChangedEvent.md 'IdleOfTheAgesLib.Skills.ISkillService.CurrentlyShowingSkillChangedEvent') | An event that is fired when the currently showing skill changes. |
