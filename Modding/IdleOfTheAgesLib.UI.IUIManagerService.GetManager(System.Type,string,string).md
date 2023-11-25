#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI.md 'IdleOfTheAgesLib.UI').[IUIManagerService](IdleOfTheAgesLib.UI.IUIManagerService.md 'IdleOfTheAgesLib.UI.IUIManagerService')

## IUIManagerService.GetManager(Type, string, string) Method

Gets the UI manager for the specific UI element.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.UI.IUIManager> GetManager(System.Type elementInterface, string instanceIdentifier, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.IUIManagerService.GetManager(System.Type,string,string).elementInterface'></a>

`elementInterface` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The Element interface to get the manager for.

<a name='IdleOfTheAgesLib.UI.IUIManagerService.GetManager(System.Type,string,string).instanceIdentifier'></a>

`instanceIdentifier` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The identifier for the instance to get.

<a name='IdleOfTheAgesLib.UI.IUIManagerService.GetManager(System.Type,string,string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to the specific manager.

#### Returns
[IdleOfTheAgesLib.Result&lt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')[IUIManager](IdleOfTheAgesLib.UI.IUIManager.md 'IdleOfTheAgesLib.UI.IUIManager')[&gt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')  
The requested UI Manager.