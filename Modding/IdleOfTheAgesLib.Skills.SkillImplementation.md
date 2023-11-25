#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.Skills](IdleOfTheAgesLib.Skills 'IdleOfTheAgesLib.Skills')

## SkillImplementation Class

A skill that can be practiced by the player.

```csharp
public abstract class SkillImplementation
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; SkillImplementation

| Constructors | |
| :--- | :--- |
| [SkillImplementation(SkillData)](IdleOfTheAgesLib.Skills.SkillImplementation.SkillImplementation(IdleOfTheAgesLib.Models.ModJsonData.SkillData) 'IdleOfTheAgesLib.Skills.SkillImplementation.SkillImplementation(IdleOfTheAgesLib.Models.ModJsonData.SkillData)') | Instantiates a new Skill instance. |

| Properties | |
| :--- | :--- |
| [CurrentSkillLevel](IdleOfTheAgesLib.Skills.SkillImplementation.CurrentSkillLevel 'IdleOfTheAgesLib.Skills.SkillImplementation.CurrentSkillLevel') | The current level of the skill. |
| [MaxSkillLevel](IdleOfTheAgesLib.Skills.SkillImplementation.MaxSkillLevel 'IdleOfTheAgesLib.Skills.SkillImplementation.MaxSkillLevel') | The maximum level of this skill. |
| [Namespace](IdleOfTheAgesLib.Skills.SkillImplementation.Namespace 'IdleOfTheAgesLib.Skills.SkillImplementation.Namespace') | The namespace the skill exists in. |
| [NamespacedID](IdleOfTheAgesLib.Skills.SkillImplementation.NamespacedID 'IdleOfTheAgesLib.Skills.SkillImplementation.NamespacedID') | The skill's namespaced ID. |
| [SkillData](IdleOfTheAgesLib.Skills.SkillImplementation.SkillData 'IdleOfTheAgesLib.Skills.SkillImplementation.SkillData') | The data for the skill. |
| [SkillUI](IdleOfTheAgesLib.Skills.SkillImplementation.SkillUI 'IdleOfTheAgesLib.Skills.SkillImplementation.SkillUI') | The type of this class's skill UI [Element](IdleOfTheAgesLib.UI.Element 'IdleOfTheAgesLib.UI.Element'). |

| Methods | |
| :--- | :--- |
| [Initialize(IServiceLibrary)](IdleOfTheAgesLib.Skills.SkillImplementation.Initialize(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary) 'IdleOfTheAgesLib.Skills.SkillImplementation.Initialize(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary)') | Initializes the skill. |
