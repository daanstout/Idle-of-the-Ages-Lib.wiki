#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI.md 'IdleOfTheAgesLib.UI')

## IElement<TDataModel> Interface

Base class for building a visual element container that requires initialization.

```csharp
public interface IElement<TDataModel> :
IdleOfTheAgesLib.UI.IElement
```
#### Type parameters

<a name='IdleOfTheAgesLib.UI.IElement_TDataModel_.TDataModel'></a>

`TDataModel`

The type of the data model.

Derived  
&#8627; [Element&lt;TElement,TDataModel&gt;](IdleOfTheAgesLib.UI.Element_TElement,TDataModel_.md 'IdleOfTheAgesLib.UI.Element<TElement,TDataModel>')  
&#8627; [IGameViewElement](IdleOfTheAgesLib.UI.Elements.IGameViewElement.md 'IdleOfTheAgesLib.UI.Elements.IGameViewElement')  
&#8627; [ISidebarElement](IdleOfTheAgesLib.UI.Elements.ISidebarElement.md 'IdleOfTheAgesLib.UI.Elements.ISidebarElement')  
&#8627; [ISkillSidebarElement](IdleOfTheAgesLib.UI.Elements.ISkillSidebarElement.md 'IdleOfTheAgesLib.UI.Elements.ISkillSidebarElement')

Implements [IElement](IdleOfTheAgesLib.UI.IElement.md 'IdleOfTheAgesLib.UI.IElement')

| Methods | |
| :--- | :--- |
| [Initialize(TDataModel)](IdleOfTheAgesLib.UI.IElement_TDataModel_.Initialize(TDataModel).md 'IdleOfTheAgesLib.UI.IElement<TDataModel>.Initialize(TDataModel)') | Initializes the element. |
