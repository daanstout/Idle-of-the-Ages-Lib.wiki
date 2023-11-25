#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI.md 'IdleOfTheAgesLib.UI')

## IUIManagerService Interface

A service to keep track of the [IUIManager](IdleOfTheAgesLib.UI.IUIManager.md 'IdleOfTheAgesLib.UI.IUIManager') instances.

```csharp
public interface IUIManagerService
```

| Methods | |
| :--- | :--- |
| [GetManager(Type, string, string)](IdleOfTheAgesLib.UI.IUIManagerService.GetManager(System.Type,string,string).md 'IdleOfTheAgesLib.UI.IUIManagerService.GetManager(System.Type, string, string)') | Gets the UI manager for the specific UI element. |
| [GetManager&lt;TElementInterface&gt;(string, string)](IdleOfTheAgesLib.UI.IUIManagerService.GetManager_TElementInterface_(string,string).md 'IdleOfTheAgesLib.UI.IUIManagerService.GetManager<TElementInterface>(string, string)') | Gets the UI manager for the specific UI element. |
| [RegisterManager(Type, Type, string)](IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager(System.Type,System.Type,string).md 'IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager(System.Type, System.Type, string)') | Registers a [IUIManager](IdleOfTheAgesLib.UI.IUIManager.md 'IdleOfTheAgesLib.UI.IUIManager'). |
| [RegisterManager&lt;TManager,TElementInterface&gt;(string)](IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager_TManager,TElementInterface_(string).md 'IdleOfTheAgesLib.UI.IUIManagerService.RegisterManager<TManager,TElementInterface>(string)') | Registers a [IUIManager](IdleOfTheAgesLib.UI.IUIManager.md 'IdleOfTheAgesLib.UI.IUIManager'). |
