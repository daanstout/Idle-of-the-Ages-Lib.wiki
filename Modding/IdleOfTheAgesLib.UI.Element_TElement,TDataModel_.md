#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI.md 'IdleOfTheAgesLib.UI')

## Element<TElement,TDataModel> Class

Base class for building a visual element container.

```csharp
public abstract class Element<TElement,TDataModel> : IdleOfTheAgesLib.UI.Element,
IdleOfTheAgesLib.UI.IElement<TDataModel>,
IdleOfTheAgesLib.UI.IElement
    where TElement : UnityEngine.UIElements.VisualElement, new()
```
#### Type parameters

<a name='IdleOfTheAgesLib.UI.Element_TElement,TDataModel_.TElement'></a>

`TElement`

<a name='IdleOfTheAgesLib.UI.Element_TElement,TDataModel_.TDataModel'></a>

`TDataModel`

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Element](IdleOfTheAgesLib.UI.Element.md 'IdleOfTheAgesLib.UI.Element') &#129106; Element<TElement,TDataModel>

Implements [IdleOfTheAgesLib.UI.IElement&lt;](IdleOfTheAgesLib.UI.IElement_TDataModel_.md 'IdleOfTheAgesLib.UI.IElement<TDataModel>')[TDataModel](IdleOfTheAgesLib.UI.Element_TElement,TDataModel_.md#IdleOfTheAgesLib.UI.Element_TElement,TDataModel_.TDataModel 'IdleOfTheAgesLib.UI.Element<TElement,TDataModel>.TDataModel')[&gt;](IdleOfTheAgesLib.UI.IElement_TDataModel_.md 'IdleOfTheAgesLib.UI.IElement<TDataModel>'), [IElement](IdleOfTheAgesLib.UI.IElement.md 'IdleOfTheAgesLib.UI.IElement')

| Constructors | |
| :--- | :--- |
| [Element()](IdleOfTheAgesLib.UI.Element_TElement,TDataModel_.Element().md 'IdleOfTheAgesLib.UI.Element<TElement,TDataModel>.Element()') | Instantiates a new [Element&lt;TElement,TDataModel&gt;](IdleOfTheAgesLib.UI.Element_TElement,TDataModel_.md 'IdleOfTheAgesLib.UI.Element<TElement,TDataModel>') object. |

| Properties | |
| :--- | :--- |
| [Data](IdleOfTheAgesLib.UI.Element_TElement,TDataModel_.Data.md 'IdleOfTheAgesLib.UI.Element<TElement,TDataModel>.Data') | The data for the visual element. |

| Methods | |
| :--- | :--- |
| [ApplyManipulator(IManipulator)](IdleOfTheAgesLib.UI.Element_TElement,TDataModel_.ApplyManipulator(UnityEngine.UIElements.IManipulator).md 'IdleOfTheAgesLib.UI.Element<TElement,TDataModel>.ApplyManipulator(UnityEngine.UIElements.IManipulator)') | Applies a [UnityEngine.UIElements.IManipulator](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.UIElements.IManipulator 'UnityEngine.UIElements.IManipulator') on the [UnityEngine.UIElements.VisualElement](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.UIElements.VisualElement 'UnityEngine.UIElements.VisualElement'). |
| [GetVisualElement()](IdleOfTheAgesLib.UI.Element_TElement,TDataModel_.GetVisualElement().md 'IdleOfTheAgesLib.UI.Element<TElement,TDataModel>.GetVisualElement()') | Rebuilds the element and its child elements.<br/><br/><br/>This function breaks down and rebuilds from the ground up when called. |
| [RebuildInternal()](IdleOfTheAgesLib.UI.Element_TElement,TDataModel_.RebuildInternal().md 'IdleOfTheAgesLib.UI.Element<TElement,TDataModel>.RebuildInternal()') | Internal rebuild function that returns the target visual element generically. |
| [RegisterCallback&lt;TEventType&gt;(EventCallback&lt;TEventType&gt;)](IdleOfTheAgesLib.UI.Element_TElement,TDataModel_.RegisterCallback_TEventType_(UnityEngine.UIElements.EventCallback_TEventType_).md 'IdleOfTheAgesLib.UI.Element<TElement,TDataModel>.RegisterCallback<TEventType>(UnityEngine.UIElements.EventCallback<TEventType>)') | Registers a callback to the target element. |
| [TranslateElement(Vector3)](IdleOfTheAgesLib.UI.Element_TElement,TDataModel_.TranslateElement(UnityEngine.Vector3).md 'IdleOfTheAgesLib.UI.Element<TElement,TDataModel>.TranslateElement(UnityEngine.Vector3)') | Translates the element based on its [UnityEngine.UIElements.VisualElement.transform](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.UIElements.VisualElement.transform 'UnityEngine.UIElements.VisualElement.transform'). |
| [UnregisterCallback&lt;TEventType&gt;(EventCallback&lt;TEventType&gt;)](IdleOfTheAgesLib.UI.Element_TElement,TDataModel_.UnregisterCallback_TEventType_(UnityEngine.UIElements.EventCallback_TEventType_).md 'IdleOfTheAgesLib.UI.Element<TElement,TDataModel>.UnregisterCallback<TEventType>(UnityEngine.UIElements.EventCallback<TEventType>)') | Unregisters a callback from the target element. |
