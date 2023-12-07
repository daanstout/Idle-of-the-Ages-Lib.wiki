#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI 'IdleOfTheAgesLib.UI').[IUIManagerService](IUIManagerService 'IdleOfTheAgesLib.UI.IUIManagerService')

## IUIManagerService.RegisterManager(Type, Type, string) Method

Registers a [IUIManager](IUIManager 'IdleOfTheAgesLib.UI.Managers.IUIManager').

```csharp
IdleOfTheAgesLib.Result RegisterManager(System.Type managerInterfaceType, System.Type managerImplementationType, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager(System.Type,System.Type,string).managerInterfaceType'></a>

`managerInterfaceType` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type of the UI manager interface.

<a name='IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager(System.Type,System.Type,string).managerImplementationType'></a>

`managerImplementationType` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type of the UI manager implementation.

<a name='IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager(System.Type,System.Type,string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to get the specific manager.

#### Returns
[Result](Result 'IdleOfTheAgesLib.Result')  
A [Result](Result 'IdleOfTheAgesLib.Result') object to check if the call was successful.