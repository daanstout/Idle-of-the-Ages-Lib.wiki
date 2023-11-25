#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.UI.Elements](IdleOfTheAgesLib.UI.Elements.md 'IdleOfTheAgesLib.UI.Elements')

## ISkillSidebarElement Interface

Represents a skill element in the sidebar menu.

```csharp
public interface ISkillSidebarElement :
IdleOfTheAgesLib.UI.IElement<IdleOfTheAgesLib.UI.Models.SkillSidebarModel>,
IdleOfTheAgesLib.UI.IElement
```

Implements [IdleOfTheAgesLib.UI.IElement&lt;](IdleOfTheAgesLib.UI.IElement_TDataModel_.md 'IdleOfTheAgesLib.UI.IElement<TDataModel>')[SkillSidebarModel](IdleOfTheAgesLib.UI.Models.SkillSidebarModel.md 'IdleOfTheAgesLib.UI.Models.SkillSidebarModel')[&gt;](IdleOfTheAgesLib.UI.IElement_TDataModel_.md 'IdleOfTheAgesLib.UI.IElement<TDataModel>'), [IElement](IdleOfTheAgesLib.UI.IElement.md 'IdleOfTheAgesLib.UI.IElement')

| Events | |
| :--- | :--- |
| [SkillClickedEvent](IdleOfTheAgesLib.UI.Elements.ISkillSidebarElement.SkillClickedEvent.md 'IdleOfTheAgesLib.UI.Elements.ISkillSidebarElement.SkillClickedEvent') | Invoked when the user clicks on the side bar element.<br/><br/><br/>The parameter is the ID of the skill that got clicked on. |
