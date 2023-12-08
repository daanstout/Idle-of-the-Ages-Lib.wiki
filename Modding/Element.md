#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Elements](IdleOfTheAgesLib.UI.Elements 'IdleOfTheAgesLib.UI.Elements')

## Element Class

Base class for building a visual element container.

```csharp
public abstract class Element :
IdleOfTheAgesLib.UI.Elements.IElement
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Element

Derived  
&#8627; [Element&lt;TElement,TDataModel&gt;](Element_TElement,TDataModel_ 'IdleOfTheAgesLib.UI.Elements.Element<TElement,TDataModel>')

Implements [IElement](IElement 'IdleOfTheAgesLib.UI.Elements.IElement')

| Properties | |
| :--- | :--- |
| [ChildElements](Element.ChildElements 'IdleOfTheAgesLib.UI.Elements.Element.ChildElements') | Gets the child elements of this element. |

| Methods | |
| :--- | :--- |
| [AddElement(Element)](Element.AddElement(Element) 'IdleOfTheAgesLib.UI.Elements.Element.AddElement(IdleOfTheAgesLib.UI.Elements.Element)') | Adds a child element to this element. |
| [ApplyManipulator(IManipulator)](Element.ApplyManipulator(IManipulator) 'IdleOfTheAgesLib.UI.Elements.Element.ApplyManipulator(UnityEngine.UIElements.IManipulator)') | Applies a [UnityEngine.UIElements.IManipulator](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.UIElements.IManipulator 'UnityEngine.UIElements.IManipulator') on the [UnityEngine.UIElements.VisualElement](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.UIElements.VisualElement 'UnityEngine.UIElements.VisualElement'). |
| [GetVisualElement()](Element.GetVisualElement() 'IdleOfTheAgesLib.UI.Elements.Element.GetVisualElement()') | Rebuilds the element and its child elements.<br/><br/><br/>This function breaks down and rebuilds from the ground up when called. |
| [InsertElement(Element, int)](Element.InsertElement(Element,int) 'IdleOfTheAgesLib.UI.Elements.Element.InsertElement(IdleOfTheAgesLib.UI.Elements.Element, int)') | Inserts a child element into this element. |
| [RebuildVisualElement()](Element.RebuildVisualElement() 'IdleOfTheAgesLib.UI.Elements.Element.RebuildVisualElement()') | Rebuilds the visual element. |
