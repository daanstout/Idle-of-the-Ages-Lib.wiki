#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Services](IdleOfTheAgesLib.UI.Services 'IdleOfTheAgesLib.UI.Services').[IElementBuilderLibrary](IElementBuilderLibrary 'IdleOfTheAgesLib.UI.Services.IElementBuilderLibrary')

## IElementBuilderLibrary.RegisterElementBuilder<TBuilderType>(string) Method

Registers an element builder to the library.

```csharp
IdleOfTheAgesLib.Result RegisterElementBuilder<TBuilderType>(string htmlTag)
    where TBuilderType : IdleOfTheAgesLib.UI.Models.IElementBuilder;
```
#### Type parameters

<a name='IdleOfTheAgesLib.UI.Services.IElementBuilderLibrary.RegisterElementBuilder_TBuilderType_(string).TBuilderType'></a>

`TBuilderType`

The type of the element builder that is being added.
#### Parameters

<a name='IdleOfTheAgesLib.UI.Services.IElementBuilderLibrary.RegisterElementBuilder_TBuilderType_(string).htmlTag'></a>

`htmlTag` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The html tag it can build.

#### Returns
[Result](Result 'IdleOfTheAgesLib.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the element was succesfully registered, and false if not.