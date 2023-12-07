#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Elements](IdleOfTheAgesLib.UI.Elements 'IdleOfTheAgesLib.UI.Elements').[Element&lt;TElement,TDataModel&gt;](Element_TElement,TDataModel_ 'IdleOfTheAgesLib.UI.Elements.Element<TElement,TDataModel>')

## Element<TElement,TDataModel>.UnregisterCallback<TEventType>(EventCallback<TEventType>) Method

Unregisters a callback from the target element.

```csharp
protected void UnregisterCallback<TEventType>(UnityEngine.UIElements.EventCallback<TEventType> callback)
    where TEventType : UnityEngine.UIElements.EventBase<TEventType>, new();
```
#### Type parameters

<a name='IdleOfTheAgesLib.UI.Elements.Element_TElement,TDataModel_.UnregisterCallback_TEventType_(UnityEngine.UIElements.EventCallback_TEventType_).TEventType'></a>

`TEventType`

The type of event to unregister from.
#### Parameters

<a name='IdleOfTheAgesLib.UI.Elements.Element_TElement,TDataModel_.UnregisterCallback_TEventType_(UnityEngine.UIElements.EventCallback_TEventType_).callback'></a>

`callback` [UnityEngine.UIElements.EventCallback&lt;](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.UIElements.EventCallback-1 'UnityEngine.UIElements.EventCallback`1')[TEventType](Element_TElement,TDataModel_.UnregisterCallback_TEventType_(EventCallback_TEventType_)#IdleOfTheAgesLib.UI.Elements.Element_TElement,TDataModel_.UnregisterCallback_TEventType_(UnityEngine.UIElements.EventCallback_TEventType_).TEventType 'IdleOfTheAgesLib.UI.Elements.Element<TElement,TDataModel>.UnregisterCallback<TEventType>(UnityEngine.UIElements.EventCallback<TEventType>).TEventType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.UIElements.EventCallback-1 'UnityEngine.UIElements.EventCallback`1')

The callback that should be removed.