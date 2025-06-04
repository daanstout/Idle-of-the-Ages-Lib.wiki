#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Services](IdleOfTheAgesLib.UI.Services 'IdleOfTheAgesLib.UI.Services').[IElementBuilderLibrary](IElementBuilderLibrary 'IdleOfTheAgesLib.UI.Services.IElementBuilderLibrary')

## IElementBuilderLibrary.RegisterElementBuilder(string, Type) Method

Registers an element builder to the library.

```csharp
IdleOfTheAgesLib.Result RegisterElementBuilder(string htmlTag, System.Type builderType);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.Services.IElementBuilderLibrary.RegisterElementBuilder(string,System.Type).htmlTag'></a>

`htmlTag` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The html tag it can build.

<a name='IdleOfTheAgesLib.UI.Services.IElementBuilderLibrary.RegisterElementBuilder(string,System.Type).builderType'></a>

`builderType` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type of the element builder that is being added.

#### Returns
[Result](Result 'IdleOfTheAgesLib.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the element was succesfully registered, and false if not.