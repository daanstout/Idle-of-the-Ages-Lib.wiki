#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Elements](IdleOfTheAgesLib.UI.Elements 'IdleOfTheAgesLib.UI.Elements')

## IElement<TDataModel> Interface

Base class for building a visual element container that requires initialization.

```csharp
public interface IElement<TDataModel> :
IdleOfTheAgesLib.UI.Elements.IElement
```
#### Type parameters

<a name='IdleOfTheAgesLib.UI.Elements.IElement_TDataModel_.TDataModel'></a>

`TDataModel`

The type of the data model.

Derived  
&#8627; [Element&lt;TElement,TDataModel&gt;](Element_TElement,TDataModel_ 'IdleOfTheAgesLib.UI.Elements.Element<TElement,TDataModel>')  
&#8627; [IGameViewElement](IGameViewElement 'IdleOfTheAgesLib.UI.Elements.IGameViewElement')  
&#8627; [IPageGroupElement](IPageGroupElement 'IdleOfTheAgesLib.UI.Elements.IPageGroupElement')  
&#8627; [IPageItemElement](IPageItemElement 'IdleOfTheAgesLib.UI.Elements.IPageItemElement')  
&#8627; [IPageListElement](IPageListElement 'IdleOfTheAgesLib.UI.Elements.IPageListElement')  
&#8627; [ISidebarElement](ISidebarElement 'IdleOfTheAgesLib.UI.Elements.ISidebarElement')  
&#8627; [ISkillSidebarElement](ISkillSidebarElement 'IdleOfTheAgesLib.UI.Elements.ISkillSidebarElement')

Implements [IElement](IElement 'IdleOfTheAgesLib.UI.Elements.IElement')

| Methods | |
| :--- | :--- |
| [InjectData(TDataModel)](IElement_TDataModel_.InjectData(TDataModel) 'IdleOfTheAgesLib.UI.Elements.IElement<TDataModel>.InjectData(TDataModel)') | Injects the element with its data model. |
