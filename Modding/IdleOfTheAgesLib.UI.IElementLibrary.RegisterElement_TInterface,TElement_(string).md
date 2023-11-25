#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI.md 'IdleOfTheAgesLib.UI').[IElementLibrary](IdleOfTheAgesLib.UI.IElementLibrary.md 'IdleOfTheAgesLib.UI.IElementLibrary')

## IElementLibrary.RegisterElement<TInterface,TElement>(string) Method

Registers an element to the library.

```csharp
IdleOfTheAgesLib.Result RegisterElement<TInterface,TElement>(string? key=null)
    where TInterface : IdleOfTheAgesLib.UI.IElement
    where TElement : IdleOfTheAgesLib.UI.Element;
```
#### Type parameters

<a name='IdleOfTheAgesLib.UI.IElementLibrary.RegisterElement_TInterface,TElement_(string).TInterface'></a>

`TInterface`

The interface of the element to register.

<a name='IdleOfTheAgesLib.UI.IElementLibrary.RegisterElement_TInterface,TElement_(string).TElement'></a>

`TElement`

The type of the element to register.
#### Parameters

<a name='IdleOfTheAgesLib.UI.IElementLibrary.RegisterElement_TInterface,TElement_(string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key of the element.

#### Returns
[Result](IdleOfTheAgesLib.Result.md 'IdleOfTheAgesLib.Result')