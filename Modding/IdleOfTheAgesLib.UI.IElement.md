#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI.md 'IdleOfTheAgesLib.UI')

## IElement Interface

Base class for building a visual element container.

```csharp
public interface IElement
```

Derived  
&#8627; [Element](IdleOfTheAgesLib.UI.Element.md 'IdleOfTheAgesLib.UI.Element')  
&#8627; [Element&lt;TElement,TDataModel&gt;](IdleOfTheAgesLib.UI.Element_TElement,TDataModel_.md 'IdleOfTheAgesLib.UI.Element<TElement,TDataModel>')  
&#8627; [IGameViewElement](IdleOfTheAgesLib.UI.Elements.IGameViewElement.md 'IdleOfTheAgesLib.UI.Elements.IGameViewElement')  
&#8627; [ISidebarElement](IdleOfTheAgesLib.UI.Elements.ISidebarElement.md 'IdleOfTheAgesLib.UI.Elements.ISidebarElement')  
&#8627; [ISkillSidebarElement](IdleOfTheAgesLib.UI.Elements.ISkillSidebarElement.md 'IdleOfTheAgesLib.UI.Elements.ISkillSidebarElement')  
&#8627; [IElement&lt;TDataModel&gt;](IdleOfTheAgesLib.UI.IElement_TDataModel_.md 'IdleOfTheAgesLib.UI.IElement<TDataModel>')  
&#8627; [ISkillView](IdleOfTheAgesLib.UI.ISkillView.md 'IdleOfTheAgesLib.UI.ISkillView')

| Methods | |
| :--- | :--- |
| [GetVisualElement()](IdleOfTheAgesLib.UI.IElement.GetVisualElement().md 'IdleOfTheAgesLib.UI.IElement.GetVisualElement()') | Rebuilds the element and its child elements.<br/><br/><br/>This function breaks down and rebuilds from the ground up when called. |
