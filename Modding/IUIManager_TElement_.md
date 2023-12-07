#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Managers](IdleOfTheAgesLib.UI.Managers 'IdleOfTheAgesLib.UI.Managers')

## IUIManager<TElement> Interface

A UI Factory that creates and manages.

```csharp
public interface IUIManager<TElement> :
IdleOfTheAgesLib.UI.Managers.IUIManager
    where TElement : IdleOfTheAgesLib.UI.Elements.IElement
```
#### Type parameters

<a name='IdleOfTheAgesLib.UI.Managers.IUIManager_TElement_.TElement'></a>

`TElement`

The type of the element the manager is managing.

Derived  
&#8627; [IGameViewManager](IGameViewManager 'IdleOfTheAgesLib.UI.Managers.IGameViewManager')  
&#8627; [IPageGroupManager](IPageGroupManager 'IdleOfTheAgesLib.UI.Managers.IPageGroupManager')  
&#8627; [IPageItemManager](IPageItemManager 'IdleOfTheAgesLib.UI.Managers.IPageItemManager')  
&#8627; [IPageListManager](IPageListManager 'IdleOfTheAgesLib.UI.Managers.IPageListManager')  
&#8627; [ISidebarManager](ISidebarManager 'IdleOfTheAgesLib.UI.Managers.ISidebarManager')  
&#8627; [ISkillSidebarManager](ISkillSidebarManager 'IdleOfTheAgesLib.UI.Managers.ISkillSidebarManager')

Implements [IUIManager](IUIManager 'IdleOfTheAgesLib.UI.Managers.IUIManager')

| Methods | |
| :--- | :--- |
| [GetElement()](IUIManager_TElement_.GetElement() 'IdleOfTheAgesLib.UI.Managers.IUIManager<TElement>.GetElement()') | Gets the UI Element this manager is managing. |
