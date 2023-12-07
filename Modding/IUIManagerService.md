#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI 'IdleOfTheAgesLib.UI')

## IUIManagerService Interface

A service to keep track of the [IUIManager](IUIManager 'IdleOfTheAgesLib.UI.Managers.IUIManager') instances.

```csharp
public interface IUIManagerService
```

| Methods | |
| :--- | :--- |
| [GetManager(Type, string, string)](IUIManagerService.GetManager(Type,string,string) 'IdleOfTheAgesLib.UI.IUIManagerService.GetManager(System.Type, string, string)') | Gets the UI manager for the specific UI element. |
| [GetManager&lt;TManager&gt;(string, string)](IUIManagerService.GetManager_TManager_(string,string) 'IdleOfTheAgesLib.UI.IUIManagerService.GetManager<TManager>(string, string)') | Gets the UI manager for the specific UI element. |
| [RegisterManager(Type, Type, string)](IUIManagerService.RegisterManager(Type,Type,string) 'IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager(System.Type, System.Type, string)') | Registers a [IUIManager](IUIManager 'IdleOfTheAgesLib.UI.Managers.IUIManager'). |
| [RegisterManager&lt;TManagerInterface,TManagerImplementation&gt;(string)](IUIManagerService.RegisterManager_TManagerInterface,TManagerImplementation_(string) 'IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager<TManagerInterface,TManagerImplementation>(string)') | Registers a [IUIManager](IUIManager 'IdleOfTheAgesLib.UI.Managers.IUIManager'). |
