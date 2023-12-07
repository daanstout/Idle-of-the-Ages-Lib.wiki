#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Elements](IdleOfTheAgesLib.UI.Elements 'IdleOfTheAgesLib.UI.Elements')

## ISkillSidebarElement Interface

Represents a skill element in the sidebar menu.

```csharp
public interface ISkillSidebarElement :
IdleOfTheAgesLib.UI.Elements.IElement<IdleOfTheAgesLib.UI.Models.SkillSidebarModel>,
IdleOfTheAgesLib.UI.Elements.IElement
```

Implements [IdleOfTheAgesLib.UI.Elements.IElement&lt;](IElement_TDataModel_ 'IdleOfTheAgesLib.UI.Elements.IElement<TDataModel>')[SkillSidebarModel](SkillSidebarModel 'IdleOfTheAgesLib.UI.Models.SkillSidebarModel')[&gt;](IElement_TDataModel_ 'IdleOfTheAgesLib.UI.Elements.IElement<TDataModel>'), [IElement](IElement 'IdleOfTheAgesLib.UI.Elements.IElement')

| Events | |
| :--- | :--- |
| [SkillClickedEvent](ISkillSidebarElement.SkillClickedEvent 'IdleOfTheAgesLib.UI.Elements.ISkillSidebarElement.SkillClickedEvent') | Invoked when the user clicks on the side bar element.<br/><br/><br/>The parameter is the ID of the skill that got clicked on. |
