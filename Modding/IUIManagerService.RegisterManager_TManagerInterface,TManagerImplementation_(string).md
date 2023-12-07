#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI 'IdleOfTheAgesLib.UI').[IUIManagerService](IUIManagerService 'IdleOfTheAgesLib.UI.IUIManagerService')

## IUIManagerService.RegisterManager<TManagerInterface,TManagerImplementation>(string) Method

Registers a [IUIManager](IUIManager 'IdleOfTheAgesLib.UI.Managers.IUIManager').

```csharp
IdleOfTheAgesLib.Result RegisterManager<TManagerInterface,TManagerImplementation>(string? key=null)
    where TManagerInterface : IdleOfTheAgesLib.UI.Managers.IUIManager
    where TManagerImplementation : TManagerInterface;
```
#### Type parameters

<a name='IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager_TManagerInterface,TManagerImplementation_(string).TManagerInterface'></a>

`TManagerInterface`

The type of the UI manager interface.

<a name='IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager_TManagerInterface,TManagerImplementation_(string).TManagerImplementation'></a>

`TManagerImplementation`

The type of the UI manager implementation.
#### Parameters

<a name='IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager_TManagerInterface,TManagerImplementation_(string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to get the specific manager.

#### Returns
[Result](Result 'IdleOfTheAgesLib.Result')  
A [Result](Result 'IdleOfTheAgesLib.Result') object to check if the call was successful.