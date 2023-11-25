#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI 'IdleOfTheAgesLib.UI').[IUIManagerService](IdleOfTheAgesLib.UI.IUIManagerService 'IdleOfTheAgesLib.UI.IUIManagerService')

## IUIManagerService.RegisterManager(Type, Type, string) Method

Registers a [IUIManager](IdleOfTheAgesLib.UI.IUIManager 'IdleOfTheAgesLib.UI.IUIManager').

```csharp
IdleOfTheAgesLib.Result RegisterManager(System.Type factoryType, System.Type elementInterface, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager(System.Type,System.Type,string).factoryType'></a>

`factoryType` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type of the UI manager.

<a name='IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager(System.Type,System.Type,string).elementInterface'></a>

`elementInterface` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The interface the manager manages instances for.

<a name='IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager(System.Type,System.Type,string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to get the specific manager.

#### Returns
[Result](IdleOfTheAgesLib.Result 'IdleOfTheAgesLib.Result')