#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI 'IdleOfTheAgesLib.UI')

## ElementInteracter<T> Class

Allows for interacting with an [Element](ElementInteracter_T_.Element 'IdleOfTheAgesLib.UI.ElementInteracter<T>.Element').

```csharp
public abstract class ElementInteracter<T> : UnityEngine.UIElements.PointerManipulator
    where T : IdleOfTheAgesLib.UI.Elements.Element
```
#### Type parameters

<a name='IdleOfTheAgesLib.UI.ElementInteracter_T_.T'></a>

`T`

The type of the [Element](ElementInteracter_T_.Element 'IdleOfTheAgesLib.UI.ElementInteracter<T>.Element') this interactor should interact with.

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [UnityEngine.UIElements.Manipulator](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.UIElements.Manipulator 'UnityEngine.UIElements.Manipulator') &#129106; [UnityEngine.UIElements.MouseManipulator](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.UIElements.MouseManipulator 'UnityEngine.UIElements.MouseManipulator') &#129106; [UnityEngine.UIElements.PointerManipulator](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.UIElements.PointerManipulator 'UnityEngine.UIElements.PointerManipulator') &#129106; ElementInteracter<T>

| Constructors | |
| :--- | :--- |
| [ElementInteracter(T)](ElementInteracter_T_.ElementInteracter(T) 'IdleOfTheAgesLib.UI.ElementInteracter<T>.ElementInteracter(T)') | Initializes a new instance of the [ElementInteracter&lt;T&gt;](ElementInteracter_T_ 'IdleOfTheAgesLib.UI.ElementInteracter<T>') class. |

| Properties | |
| :--- | :--- |
| [Element](ElementInteracter_T_.Element 'IdleOfTheAgesLib.UI.ElementInteracter<T>.Element') | Gets the element we are interacting with. |
| [PointerFrameDelta](ElementInteracter_T_.PointerFrameDelta 'IdleOfTheAgesLib.UI.ElementInteracter<T>.PointerFrameDelta') | Gets the change in pointer position from the last frame. |
| [PointerPreviousPosition](ElementInteracter_T_.PointerPreviousPosition 'IdleOfTheAgesLib.UI.ElementInteracter<T>.PointerPreviousPosition') | Gets the position of the pointer at the previous frame. |
| [PointerStartDelta](ElementInteracter_T_.PointerStartDelta 'IdleOfTheAgesLib.UI.ElementInteracter<T>.PointerStartDelta') | Gets the change in pointer position from when the dragging started. |
| [PointerStartPosition](ElementInteracter_T_.PointerStartPosition 'IdleOfTheAgesLib.UI.ElementInteracter<T>.PointerStartPosition') | Gets the start position of the pointer in world space when dragging started. |
| [TargetStartPosition](ElementInteracter_T_.TargetStartPosition 'IdleOfTheAgesLib.UI.ElementInteracter<T>.TargetStartPosition') | Gets the start position in world space of the element when dragging started. |

| Methods | |
| :--- | :--- |
| [OnPointerDown(PointerDownEvent)](ElementInteracter_T_.OnPointerDown(PointerDownEvent) 'IdleOfTheAgesLib.UI.ElementInteracter<T>.OnPointerDown(UnityEngine.UIElements.PointerDownEvent)') | Called when dragging starts. |
| [OnPointerMove(PointerMoveEvent)](ElementInteracter_T_.OnPointerMove(PointerMoveEvent) 'IdleOfTheAgesLib.UI.ElementInteracter<T>.OnPointerMove(UnityEngine.UIElements.PointerMoveEvent)') | Called when the pointer moves while dragging. |
| [OnPointerUp(PointerUpEvent)](ElementInteracter_T_.OnPointerUp(PointerUpEvent) 'IdleOfTheAgesLib.UI.ElementInteracter<T>.OnPointerUp(UnityEngine.UIElements.PointerUpEvent)') | Called when dragging ends. |
| [RegisterCallbacksOnTarget()](ElementInteracter_T_.RegisterCallbacksOnTarget() 'IdleOfTheAgesLib.UI.ElementInteracter<T>.RegisterCallbacksOnTarget()') | <br/><br/>Called to register event callbacks on the target element. |
| [UnregisterCallbacksFromTarget()](ElementInteracter_T_.UnregisterCallbacksFromTarget() 'IdleOfTheAgesLib.UI.ElementInteracter<T>.UnregisterCallbacksFromTarget()') | <br/><br/>Called to unregister event callbacks from the target element. |
