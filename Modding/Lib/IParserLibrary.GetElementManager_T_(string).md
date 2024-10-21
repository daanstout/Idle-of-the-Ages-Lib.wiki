#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Parsing](IdleOfTheAgesLib.UI.Parsing 'IdleOfTheAgesLib.UI.Parsing').[IParserLibrary](IParserLibrary 'IdleOfTheAgesLib.UI.Parsing.IParserLibrary')

## IParserLibrary.GetElementManager<T>(string) Method

Gets the parser for the specific tag.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.UI.Elements.ElementManager<T>> GetElementManager<T>(string tag)
    where T : new();
```
#### Type parameters

<a name='IdleOfTheAgesLib.UI.Parsing.IParserLibrary.GetElementManager_T_(string).T'></a>

`T`

The type of UI element it should return.  
  
This should only be used by the platform that also manages the UI.
#### Parameters

<a name='IdleOfTheAgesLib.UI.Parsing.IParserLibrary.GetElementManager_T_(string).tag'></a>

`tag` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The tag to get the parser for.

#### Returns
[IdleOfTheAgesLib.Result&lt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')[IdleOfTheAgesLib.UI.Elements.ElementManager&lt;](ElementManager_T_ 'IdleOfTheAgesLib.UI.Elements.ElementManager<T>')[T](IParserLibrary.GetElementManager_T_(string)#IdleOfTheAgesLib.UI.Parsing.IParserLibrary.GetElementManager_T_(string).T 'IdleOfTheAgesLib.UI.Parsing.IParserLibrary.GetElementManager<T>(string).T')[&gt;](ElementManager_T_ 'IdleOfTheAgesLib.UI.Elements.ElementManager<T>')[&gt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')  
The requested parser.