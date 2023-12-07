#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI 'IdleOfTheAgesLib.UI').[IUIManagerService](IUIManagerService 'IdleOfTheAgesLib.UI.IUIManagerService')

## IUIManagerService.GetManager(Type, string, string) Method

Gets the UI manager for the specific UI element.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.UI.Managers.IUIManager> GetManager(System.Type managerType, string instanceIdentifier, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.IUIManagerService.GetManager(System.Type,string,string).managerType'></a>

`managerType` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type of the manager to get.

<a name='IdleOfTheAgesLib.UI.IUIManagerService.GetManager(System.Type,string,string).instanceIdentifier'></a>

`instanceIdentifier` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The identifier for the instance to get.

<a name='IdleOfTheAgesLib.UI.IUIManagerService.GetManager(System.Type,string,string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to the specific manager.

#### Returns
[IdleOfTheAgesLib.Result&lt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')[IUIManager](IUIManager 'IdleOfTheAgesLib.UI.Managers.IUIManager')[&gt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')  
The requested UI Manager.