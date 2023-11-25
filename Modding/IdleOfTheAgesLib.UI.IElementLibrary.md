#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI 'IdleOfTheAgesLib.UI')

## IElementLibrary Interface

A library that registers UI Elements so they can be used by [IUIManager](IdleOfTheAgesLib.UI.IUIManager 'IdleOfTheAgesLib.UI.IUIManager')s.

```csharp
public interface IElementLibrary
```

| Methods | |
| :--- | :--- |
| [GetElement(Type, string)](IdleOfTheAgesLib.UI.IElementLibrary.GetElement(System.Type,string) 'IdleOfTheAgesLib.UI.IElementLibrary.GetElement(System.Type, string)') | Gets the element registered for the provided interface. |
| [GetElement&lt;TElement&gt;(string)](IdleOfTheAgesLib.UI.IElementLibrary.GetElement_TElement_(string) 'IdleOfTheAgesLib.UI.IElementLibrary.GetElement<TElement>(string)') | Gets the element registered for the provided interface. |
| [RegisterElement(Type, Type, string)](IdleOfTheAgesLib.UI.IElementLibrary.RegisterElement(System.Type,System.Type,string) 'IdleOfTheAgesLib.UI.IElementLibrary.RegisterElement(System.Type, System.Type, string)') | Registers an element to the library. |
| [RegisterElement&lt;TInterface,TElement&gt;(string)](IdleOfTheAgesLib.UI.IElementLibrary.RegisterElement_TInterface,TElement_(string) 'IdleOfTheAgesLib.UI.IElementLibrary.RegisterElement<TInterface,TElement>(string)') | Registers an element to the library. |
