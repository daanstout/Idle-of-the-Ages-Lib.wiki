#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.UI\.Services](IdleOfTheAgesLib.UI.Services 'IdleOfTheAgesLib\.UI\.Services').[IElementBuilderLibrary](IElementBuilderLibrary 'IdleOfTheAgesLib\.UI\.Services\.IElementBuilderLibrary')

## IElementBuilderLibrary\.RegisterElementBuilder Method

| Overloads | |
| :--- | :--- |
| [RegisterElementBuilder\(string, Type\)](IElementBuilderLibrary.RegisterElementBuilder#IdleOfTheAgesLib.UI.Services.IElementBuilderLibrary.RegisterElementBuilder(string,System.Type) 'IdleOfTheAgesLib\.UI\.Services\.IElementBuilderLibrary\.RegisterElementBuilder\(string, System\.Type\)') | Registers an element builder to the library\. |
| [RegisterElementBuilder&lt;TBuilderType&gt;\(string\)](IElementBuilderLibrary.RegisterElementBuilder#IdleOfTheAgesLib.UI.Services.IElementBuilderLibrary.RegisterElementBuilder_TBuilderType_(string) 'IdleOfTheAgesLib\.UI\.Services\.IElementBuilderLibrary\.RegisterElementBuilder\<TBuilderType\>\(string\)') | Registers an element builder to the library\. |

<a name='IdleOfTheAgesLib.UI.Services.IElementBuilderLibrary.RegisterElementBuilder(string,System.Type)'></a>

## IElementBuilderLibrary\.RegisterElementBuilder\(string, Type\) Method

Registers an element builder to the library\.

```csharp
IdleOfTheAgesLib.Result RegisterElementBuilder(string htmlTag, System.Type builderType);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.Services.IElementBuilderLibrary.RegisterElementBuilder(string,System.Type).htmlTag'></a>

`htmlTag` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The html tag it can build\.

<a name='IdleOfTheAgesLib.UI.Services.IElementBuilderLibrary.RegisterElementBuilder(string,System.Type).builderType'></a>

`builderType` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The type of the element builder that is being added\.

#### Returns
[Result](Result 'IdleOfTheAgesLib\.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if the element was succesfully registered, and false if not\.

<a name='IdleOfTheAgesLib.UI.Services.IElementBuilderLibrary.RegisterElementBuilder_TBuilderType_(string)'></a>

## IElementBuilderLibrary\.RegisterElementBuilder\<TBuilderType\>\(string\) Method

Registers an element builder to the library\.

```csharp
IdleOfTheAgesLib.Result RegisterElementBuilder<TBuilderType>(string htmlTag)
    where TBuilderType : IdleOfTheAgesLib.UI.Models.IElementBuilder;
```
#### Type parameters

<a name='IdleOfTheAgesLib.UI.Services.IElementBuilderLibrary.RegisterElementBuilder_TBuilderType_(string).TBuilderType'></a>

`TBuilderType`

The type of the element builder that is being added\.
#### Parameters

<a name='IdleOfTheAgesLib.UI.Services.IElementBuilderLibrary.RegisterElementBuilder_TBuilderType_(string).htmlTag'></a>

`htmlTag` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The html tag it can build\.

#### Returns
[Result](Result 'IdleOfTheAgesLib\.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if the element was succesfully registered, and false if not\.