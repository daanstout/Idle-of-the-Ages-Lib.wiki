#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI 'IdleOfTheAgesLib.UI').[IUIManagerService](IUIManagerService 'IdleOfTheAgesLib.UI.IUIManagerService')

## IUIManagerService.GetManager<TManager>(string, string) Method

Gets the UI manager for the specific UI element.

```csharp
IdleOfTheAgesLib.Result<TManager> GetManager<TManager>(string instanceIdentifier, string? key=null)
    where TManager : IdleOfTheAgesLib.UI.Managers.IUIManager;
```
#### Type parameters

<a name='IdleOfTheAgesLib.UI.IUIManagerService.GetManager_TManager_(string,string).TManager'></a>

`TManager`

The type of the manager to get.
#### Parameters

<a name='IdleOfTheAgesLib.UI.IUIManagerService.GetManager_TManager_(string,string).instanceIdentifier'></a>

`instanceIdentifier` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The identifier for the instance to get.

<a name='IdleOfTheAgesLib.UI.IUIManagerService.GetManager_TManager_(string,string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to the specific manager.

#### Returns
[IdleOfTheAgesLib.Result&lt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')[TManager](IUIManagerService.GetManager_TManager_(string,string)#IdleOfTheAgesLib.UI.IUIManagerService.GetManager_TManager_(string,string).TManager 'IdleOfTheAgesLib.UI.IUIManagerService.GetManager<TManager>(string, string).TManager')[&gt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')  
The requested UI Manager.