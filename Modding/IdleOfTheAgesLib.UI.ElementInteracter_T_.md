#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI.md 'IdleOfTheAgesLib.UI')

## ElementInteracter<T> Class

Allows for interacting with an [Element](IdleOfTheAgesLib.UI.Element.md 'IdleOfTheAgesLib.UI.Element').

```csharp
public abstract class ElementInteracter<T> : UnityEngine.UIElements.PointerManipulator
    where T : IdleOfTheAgesLib.UI.Element
```
#### Type parameters

<a name='IdleOfTheAgesLib.UI.ElementInteracter_T_.T'></a>

`T`

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [UnityEngine.UIElements.Manipulator](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.UIElements.Manipulator 'UnityEngine.UIElements.Manipulator') &#129106; [UnityEngine.UIElements.MouseManipulator](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.UIElements.MouseManipulator 'UnityEngine.UIElements.MouseManipulator') &#129106; [UnityEngine.UIElements.PointerManipulator](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.UIElements.PointerManipulator 'UnityEngine.UIElements.PointerManipulator') &#129106; ElementInteracter<T>

| Constructors | |
| :--- | :--- |
| [ElementInteracter(T)](IdleOfTheAgesLib.UI.ElementInteracter_T_.ElementInteracter(T).md 'IdleOfTheAgesLib.UI.ElementInteracter<T>.ElementInteracter(T)') | Instantiates a new [ElementInteracter&lt;T&gt;](IdleOfTheAgesLib.UI.ElementInteracter_T_.md 'IdleOfTheAgesLib.UI.ElementInteracter<T>'). |

| Fields | |
| :--- | :--- |
| [element](IdleOfTheAgesLib.UI.ElementInteracter_T_.element.md 'IdleOfTheAgesLib.UI.ElementInteracter<T>.element') | The element we are interacting with. |

| Properties | |
| :--- | :--- |
| [PointerFrameDelta](IdleOfTheAgesLib.UI.ElementInteracter_T_.PointerFrameDelta.md 'IdleOfTheAgesLib.UI.ElementInteracter<T>.PointerFrameDelta') | The change in pointer position from the last frame. |
| [PointerPreviousPosition](IdleOfTheAgesLib.UI.ElementInteracter_T_.PointerPreviousPosition.md 'IdleOfTheAgesLib.UI.ElementInteracter<T>.PointerPreviousPosition') | The position of the pointer at the previous frame. |
| [PointerStartDelta](IdleOfTheAgesLib.UI.ElementInteracter_T_.PointerStartDelta.md 'IdleOfTheAgesLib.UI.ElementInteracter<T>.PointerStartDelta') | The change in pointer position from when the dragging started. |
| [PointerStartPosition](IdleOfTheAgesLib.UI.ElementInteracter_T_.PointerStartPosition.md 'IdleOfTheAgesLib.UI.ElementInteracter<T>.PointerStartPosition') | The start position of the pointer in world space when dragging started. |
| [TargetStartPosition](IdleOfTheAgesLib.UI.ElementInteracter_T_.TargetStartPosition.md 'IdleOfTheAgesLib.UI.ElementInteracter<T>.TargetStartPosition') | The start position in world space of the element when dragging started. |

| Methods | |
| :--- | :--- |
| [OnPointerDown(PointerDownEvent)](IdleOfTheAgesLib.UI.ElementInteracter_T_.OnPointerDown(UnityEngine.UIElements.PointerDownEvent).md 'IdleOfTheAgesLib.UI.ElementInteracter<T>.OnPointerDown(UnityEngine.UIElements.PointerDownEvent)') | Called when dragging starts. |
| [OnPointerMove(PointerMoveEvent)](IdleOfTheAgesLib.UI.ElementInteracter_T_.OnPointerMove(UnityEngine.UIElements.PointerMoveEvent).md 'IdleOfTheAgesLib.UI.ElementInteracter<T>.OnPointerMove(UnityEngine.UIElements.PointerMoveEvent)') | Called when the pointer moves while dragging. |
| [OnPointerUp(PointerUpEvent)](IdleOfTheAgesLib.UI.ElementInteracter_T_.OnPointerUp(UnityEngine.UIElements.PointerUpEvent).md 'IdleOfTheAgesLib.UI.ElementInteracter<T>.OnPointerUp(UnityEngine.UIElements.PointerUpEvent)') | Called when dragging ends. |
| [RegisterCallbacksOnTarget()](IdleOfTheAgesLib.UI.ElementInteracter_T_.RegisterCallbacksOnTarget().md 'IdleOfTheAgesLib.UI.ElementInteracter<T>.RegisterCallbacksOnTarget()') | <br/><br/>Called to register event callbacks on the target element. |
| [UnregisterCallbacksFromTarget()](IdleOfTheAgesLib.UI.ElementInteracter_T_.UnregisterCallbacksFromTarget().md 'IdleOfTheAgesLib.UI.ElementInteracter<T>.UnregisterCallbacksFromTarget()') | <br/><br/>Called to unregister event callbacks from the target element. |
