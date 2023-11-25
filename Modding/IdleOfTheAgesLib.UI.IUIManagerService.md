#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI 'IdleOfTheAgesLib.UI')

## IUIManagerService Interface

A service to keep track of the [IUIManager](IdleOfTheAgesLib.UI.IUIManager 'IdleOfTheAgesLib.UI.IUIManager') instances.

```csharp
public interface IUIManagerService
```

| Methods | |
| :--- | :--- |
| [GetManager(Type, string, string)](IdleOfTheAgesLib.UI.IUIManagerService.GetManager(System.Type,string,string) 'IdleOfTheAgesLib.UI.IUIManagerService.GetManager(System.Type, string, string)') | Gets the UI manager for the specific UI element. |
| [GetManager&lt;TElementInterface&gt;(string, string)](IdleOfTheAgesLib.UI.IUIManagerService.GetManager_TElementInterface_(string,string) 'IdleOfTheAgesLib.UI.IUIManagerService.GetManager<TElementInterface>(string, string)') | Gets the UI manager for the specific UI element. |
| [RegisterManager(Type, Type, string)](IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager(System.Type,System.Type,string) 'IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager(System.Type, System.Type, string)') | Registers a [IUIManager](IdleOfTheAgesLib.UI.IUIManager 'IdleOfTheAgesLib.UI.IUIManager'). |
| [RegisterManager&lt;TManager,TElementInterface&gt;(string)](IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager_TManager,TElementInterface_(string) 'IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager<TManager,TElementInterface>(string)') | Registers a [IUIManager](IdleOfTheAgesLib.UI.IUIManager 'IdleOfTheAgesLib.UI.IUIManager'). |
