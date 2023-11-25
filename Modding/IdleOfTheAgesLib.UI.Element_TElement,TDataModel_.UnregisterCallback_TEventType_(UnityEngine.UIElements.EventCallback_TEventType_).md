#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI 'IdleOfTheAgesLib.UI').[Element&lt;TElement,TDataModel&gt;](IdleOfTheAgesLib.UI.Element_TElement,TDataModel_ 'IdleOfTheAgesLib.UI.Element<TElement,TDataModel>')

## Element<TElement,TDataModel>.UnregisterCallback<TEventType>(EventCallback<TEventType>) Method

Unregisters a callback from the target element.

```csharp
protected void UnregisterCallback<TEventType>(UnityEngine.UIElements.EventCallback<TEventType> callback)
    where TEventType : UnityEngine.UIElements.EventBase<TEventType>, new();
```
#### Type parameters

<a name='IdleOfTheAgesLib.UI.Element_TElement,TDataModel_.UnregisterCallback_TEventType_(UnityEngine.UIElements.EventCallback_TEventType_).TEventType'></a>

`TEventType`

The type of event to unregister from.
#### Parameters

<a name='IdleOfTheAgesLib.UI.Element_TElement,TDataModel_.UnregisterCallback_TEventType_(UnityEngine.UIElements.EventCallback_TEventType_).callback'></a>

`callback` [UnityEngine.UIElements.EventCallback&lt;](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.UIElements.EventCallback-1 'UnityEngine.UIElements.EventCallback`1')[TEventType](IdleOfTheAgesLib.UI.Element_TElement,TDataModel_.UnregisterCallback_TEventType_(UnityEngine.UIElements.EventCallback_TEventType_)#IdleOfTheAgesLib.UI.Element_TElement,TDataModel_.UnregisterCallback_TEventType_(UnityEngine.UIElements.EventCallback_TEventType_).TEventType 'IdleOfTheAgesLib.UI.Element<TElement,TDataModel>.UnregisterCallback<TEventType>(UnityEngine.UIElements.EventCallback<TEventType>).TEventType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.UIElements.EventCallback-1 'UnityEngine.UIElements.EventCallback`1')

The callback that should be removed.