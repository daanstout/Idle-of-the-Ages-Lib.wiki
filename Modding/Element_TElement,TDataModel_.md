#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Elements](IdleOfTheAgesLib.UI.Elements 'IdleOfTheAgesLib.UI.Elements')

## Element<TElement,TDataModel> Class

Base class for building a visual element container.

```csharp
public abstract class Element<TElement,TDataModel> : IdleOfTheAgesLib.UI.Elements.Element,
IdleOfTheAgesLib.UI.Elements.IElement<TDataModel>,
IdleOfTheAgesLib.UI.Elements.IElement
    where TElement : UnityEngine.UIElements.VisualElement, new()
```
#### Type parameters

<a name='IdleOfTheAgesLib.UI.Elements.Element_TElement,TDataModel_.TElement'></a>

`TElement`

The type of the [UnityEngine.UIElements.VisualElement](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.UIElements.VisualElement 'UnityEngine.UIElements.VisualElement') this element should create.

<a name='IdleOfTheAgesLib.UI.Elements.Element_TElement,TDataModel_.TDataModel'></a>

`TDataModel`

The type of the data model this element needs to render correctly.

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Element](Element 'IdleOfTheAgesLib.UI.Elements.Element') &#129106; Element<TElement,TDataModel>

Implements [IdleOfTheAgesLib.UI.Elements.IElement&lt;](IElement_TDataModel_ 'IdleOfTheAgesLib.UI.Elements.IElement<TDataModel>')[TDataModel](Element_TElement,TDataModel_#IdleOfTheAgesLib.UI.Elements.Element_TElement,TDataModel_.TDataModel 'IdleOfTheAgesLib.UI.Elements.Element<TElement,TDataModel>.TDataModel')[&gt;](IElement_TDataModel_ 'IdleOfTheAgesLib.UI.Elements.IElement<TDataModel>'), [IElement](IElement 'IdleOfTheAgesLib.UI.Elements.IElement')

| Constructors | |
| :--- | :--- |
| [Element()](Element_TElement,TDataModel_.Element() 'IdleOfTheAgesLib.UI.Elements.Element<TElement,TDataModel>.Element()') | Initializes a new instance of the [Element&lt;TElement,TDataModel&gt;](Element_TElement,TDataModel_ 'IdleOfTheAgesLib.UI.Elements.Element<TElement,TDataModel>') class. |

| Properties | |
| :--- | :--- |
| [Data](Element_TElement,TDataModel_.Data 'IdleOfTheAgesLib.UI.Elements.Element<TElement,TDataModel>.Data') | Gets the data for the visual element. |

| Methods | |
| :--- | :--- |
| [ApplyManipulator(IManipulator)](Element_TElement,TDataModel_.ApplyManipulator(IManipulator) 'IdleOfTheAgesLib.UI.Elements.Element<TElement,TDataModel>.ApplyManipulator(UnityEngine.UIElements.IManipulator)') | Applies a [UnityEngine.UIElements.IManipulator](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.UIElements.IManipulator 'UnityEngine.UIElements.IManipulator') on the [UnityEngine.UIElements.VisualElement](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.UIElements.VisualElement 'UnityEngine.UIElements.VisualElement'). |
| [GetVisualElement()](Element_TElement,TDataModel_.GetVisualElement() 'IdleOfTheAgesLib.UI.Elements.Element<TElement,TDataModel>.GetVisualElement()') | Rebuilds the element and its child elements.<br/><br/><br/>This function breaks down and rebuilds from the ground up when called. |
| [Initialize()](Element_TElement,TDataModel_.Initialize() 'IdleOfTheAgesLib.UI.Elements.Element<TElement,TDataModel>.Initialize()') | Should not be used. Throws an exception. Instead, call [IdleOfTheAgesLib.UI.Elements.Element&lt;&gt;.Initialize(@1)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.UI.Elements.Element-2.Initialize#IdleOfTheAgesLib_UI_Elements_Element_2_Initialize__1_ 'IdleOfTheAgesLib.UI.Elements.Element`2.Initialize(`1)'). |
| [RebuildInternal()](Element_TElement,TDataModel_.RebuildInternal() 'IdleOfTheAgesLib.UI.Elements.Element<TElement,TDataModel>.RebuildInternal()') | Internal rebuild function that returns the target visual element generically. |
| [RegisterCallback&lt;TEventType&gt;(EventCallback&lt;TEventType&gt;)](Element_TElement,TDataModel_.RegisterCallback_TEventType_(EventCallback_TEventType_) 'IdleOfTheAgesLib.UI.Elements.Element<TElement,TDataModel>.RegisterCallback<TEventType>(UnityEngine.UIElements.EventCallback<TEventType>)') | Registers a callback to the target element. |
| [TranslateElement(Vector3)](Element_TElement,TDataModel_.TranslateElement(Vector3) 'IdleOfTheAgesLib.UI.Elements.Element<TElement,TDataModel>.TranslateElement(UnityEngine.Vector3)') | Translates the element based on its [UnityEngine.UIElements.VisualElement.transform](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.UIElements.VisualElement.transform 'UnityEngine.UIElements.VisualElement.transform'). |
| [UnregisterCallback&lt;TEventType&gt;(EventCallback&lt;TEventType&gt;)](Element_TElement,TDataModel_.UnregisterCallback_TEventType_(EventCallback_TEventType_) 'IdleOfTheAgesLib.UI.Elements.Element<TElement,TDataModel>.UnregisterCallback<TEventType>(UnityEngine.UIElements.EventCallback<TEventType>)') | Unregisters a callback from the target element. |
