#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI.md 'IdleOfTheAgesLib.UI')

## Element Class

Base class for building a visual element container.

```csharp
public abstract class Element :
IdleOfTheAgesLib.UI.IElement
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Element

Derived  
&#8627; [Element&lt;TElement,TDataModel&gt;](IdleOfTheAgesLib.UI.Element_TElement,TDataModel_.md 'IdleOfTheAgesLib.UI.Element<TElement,TDataModel>')

Implements [IElement](IdleOfTheAgesLib.UI.IElement.md 'IdleOfTheAgesLib.UI.IElement')

| Fields | |
| :--- | :--- |
| [childElements](IdleOfTheAgesLib.UI.Element.childElements.md 'IdleOfTheAgesLib.UI.Element.childElements') | The child elements of this element. |

| Methods | |
| :--- | :--- |
| [AddElement(Element)](IdleOfTheAgesLib.UI.Element.AddElement(IdleOfTheAgesLib.UI.Element).md 'IdleOfTheAgesLib.UI.Element.AddElement(IdleOfTheAgesLib.UI.Element)') | Adds a child element to this element. |
| [ApplyManipulator(IManipulator)](IdleOfTheAgesLib.UI.Element.ApplyManipulator(UnityEngine.UIElements.IManipulator).md 'IdleOfTheAgesLib.UI.Element.ApplyManipulator(UnityEngine.UIElements.IManipulator)') | Applies a [UnityEngine.UIElements.IManipulator](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.UIElements.IManipulator 'UnityEngine.UIElements.IManipulator') on the [UnityEngine.UIElements.VisualElement](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.UIElements.VisualElement 'UnityEngine.UIElements.VisualElement'). |
| [GetVisualElement()](IdleOfTheAgesLib.UI.Element.GetVisualElement().md 'IdleOfTheAgesLib.UI.Element.GetVisualElement()') | Rebuilds the element and its child elements.<br/><br/><br/>This function breaks down and rebuilds from the ground up when called. |
| [Initialize()](IdleOfTheAgesLib.UI.Element.Initialize().md 'IdleOfTheAgesLib.UI.Element.Initialize()') | Initializes the element. |
| [InsertElement(Element, int)](IdleOfTheAgesLib.UI.Element.InsertElement(IdleOfTheAgesLib.UI.Element,int).md 'IdleOfTheAgesLib.UI.Element.InsertElement(IdleOfTheAgesLib.UI.Element, int)') | Inserts a child element into this element. |
