#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Parsing](IdleOfTheAgesLib.UI.Parsing 'IdleOfTheAgesLib.UI.Parsing').[IParserLibrary](IParserLibrary 'IdleOfTheAgesLib.UI.Parsing.IParserLibrary')

## IParserLibrary.GetElementManager(string) Method

Gets the parser for the specific tag.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.UI.Elements.ElementManager> GetElementManager(string tag);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.Parsing.IParserLibrary.GetElementManager(string).tag'></a>

`tag` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The tag to get the parser for.

#### Returns
[IdleOfTheAgesLib.Result&lt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')[ElementManager](ElementManager 'IdleOfTheAgesLib.UI.Elements.ElementManager')[&gt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')  
The requested parser.