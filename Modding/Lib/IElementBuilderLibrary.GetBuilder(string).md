#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.UI\.Services](IdleOfTheAgesLib.UI.Services 'IdleOfTheAgesLib\.UI\.Services').[IElementBuilderLibrary](IElementBuilderLibrary 'IdleOfTheAgesLib\.UI\.Services\.IElementBuilderLibrary')

## IElementBuilderLibrary\.GetBuilder\(string\) Method

Gets an element builder for the specified tag\.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.UI.Models.IElementBuilder> GetBuilder(string htmlTag);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.Services.IElementBuilderLibrary.GetBuilder(string).htmlTag'></a>

`htmlTag` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The tag to get the builder for\.

#### Returns
[IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[IElementBuilder](IElementBuilder 'IdleOfTheAgesLib\.UI\.Models\.IElementBuilder')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')  
The requested builder\.