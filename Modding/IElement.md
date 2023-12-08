#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Elements](IdleOfTheAgesLib.UI.Elements 'IdleOfTheAgesLib.UI.Elements')

## IElement Interface

Base class for building a visual element container.

```csharp
public interface IElement
```

Derived  
&#8627; [Element](Element 'IdleOfTheAgesLib.UI.Elements.Element')  
&#8627; [Element&lt;TElement,TDataModel&gt;](Element_TElement,TDataModel_ 'IdleOfTheAgesLib.UI.Elements.Element<TElement,TDataModel>')  
&#8627; [IElement&lt;TDataModel&gt;](IElement_TDataModel_ 'IdleOfTheAgesLib.UI.Elements.IElement<TDataModel>')  
&#8627; [IGameViewElement](IGameViewElement 'IdleOfTheAgesLib.UI.Elements.IGameViewElement')  
&#8627; [IPageGroupElement](IPageGroupElement 'IdleOfTheAgesLib.UI.Elements.IPageGroupElement')  
&#8627; [IPageItemElement](IPageItemElement 'IdleOfTheAgesLib.UI.Elements.IPageItemElement')  
&#8627; [IPageListElement](IPageListElement 'IdleOfTheAgesLib.UI.Elements.IPageListElement')  
&#8627; [ISidebarElement](ISidebarElement 'IdleOfTheAgesLib.UI.Elements.ISidebarElement')  
&#8627; [ISkillSidebarElement](ISkillSidebarElement 'IdleOfTheAgesLib.UI.Elements.ISkillSidebarElement')  
&#8627; [ISkillView](ISkillView 'IdleOfTheAgesLib.UI.Elements.ISkillView')

| Methods | |
| :--- | :--- |
| [GetVisualElement()](IElement.GetVisualElement() 'IdleOfTheAgesLib.UI.Elements.IElement.GetVisualElement()') | Rebuilds the element and its child elements.<br/><br/><br/>This function breaks down and rebuilds from the ground up when called. |
| [RebuildVisualElement()](IElement.RebuildVisualElement() 'IdleOfTheAgesLib.UI.Elements.IElement.RebuildVisualElement()') | Rebuilds the visual element. |
