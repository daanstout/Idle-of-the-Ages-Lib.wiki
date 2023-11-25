#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI.md 'IdleOfTheAgesLib.UI').[IUIManagerService](IdleOfTheAgesLib.UI.IUIManagerService.md 'IdleOfTheAgesLib.UI.IUIManagerService')

## IUIManagerService.RegisterManager<TManager,TElementInterface>(string) Method

Registers a [IUIManager](IdleOfTheAgesLib.UI.IUIManager.md 'IdleOfTheAgesLib.UI.IUIManager').

```csharp
IdleOfTheAgesLib.Result RegisterManager<TManager,TElementInterface>(string? key=null)
    where TManager : IdleOfTheAgesLib.UI.IUIManager
    where TElementInterface : IdleOfTheAgesLib.UI.IElement;
```
#### Type parameters

<a name='IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager_TManager,TElementInterface_(string).TManager'></a>

`TManager`

The type of the UI manager.

<a name='IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager_TManager,TElementInterface_(string).TElementInterface'></a>

`TElementInterface`

The interface the manager manages instances for.
#### Parameters

<a name='IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager_TManager,TElementInterface_(string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to get the specific manager.

#### Returns
[Result](IdleOfTheAgesLib.Result.md 'IdleOfTheAgesLib.Result')