#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.Skills](IdleOfTheAgesLib.Skills 'IdleOfTheAgesLib.Skills')

## ISkillService Interface

A service that keeps track of all available skills.

```csharp
public interface ISkillService
```

| Properties | |
| :--- | :--- |
| [CurrentlyShowingSkill](IdleOfTheAgesLib.Skills.ISkillService.CurrentlyShowingSkill 'IdleOfTheAgesLib.Skills.ISkillService.CurrentlyShowingSkill') | The skill that should be shown. |

| Methods | |
| :--- | :--- |
| [ChangeShowingSkill(string)](IdleOfTheAgesLib.Skills.ISkillService.ChangeShowingSkill(string) 'IdleOfTheAgesLib.Skills.ISkillService.ChangeShowingSkill(string)') | Changes the skill that is being shown. |
| [GetSkills()](IdleOfTheAgesLib.Skills.ISkillService.GetSkills() 'IdleOfTheAgesLib.Skills.ISkillService.GetSkills()') | Gets all skills currently registered in the game. |
| [RegisterSkillData(SkillData)](IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillData(IdleOfTheAgesLib.Models.ModJsonData.SkillData) 'IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillData(IdleOfTheAgesLib.Models.ModJsonData.SkillData)') | Registers the skill data for a skill to the game. |
| [RegisterSkillImplementation(Type, string)](IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation(System.Type,string) 'IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation(System.Type, string)') | Registers the implementation for a skill to the game. |
| [RegisterSkillImplementation&lt;TSkill&gt;(string)](IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation_TSkill_(string) 'IdleOfTheAgesLib.Skills.ISkillService.RegisterSkillImplementation<TSkill>(string)') | Registers the implementation for a skill to the game. |

| Events | |
| :--- | :--- |
| [CurrentlyShowingSkillChangedEvent](IdleOfTheAgesLib.Skills.ISkillService.CurrentlyShowingSkillChangedEvent 'IdleOfTheAgesLib.Skills.ISkillService.CurrentlyShowingSkillChangedEvent') | An event that is fired when the currently showing skill changes. |
