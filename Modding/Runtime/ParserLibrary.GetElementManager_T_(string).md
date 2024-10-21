#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.UI.Parsing](IdleOfTheAgesRuntime.UI.Parsing 'IdleOfTheAgesRuntime.UI.Parsing').[ParserLibrary](ParserLibrary 'IdleOfTheAgesRuntime.UI.Parsing.ParserLibrary')

## ParserLibrary.GetElementManager<T>(string) Method

Gets the parser for the specific tag.

```csharp
public IdleOfTheAgesLib.Result<IdleOfTheAgesLib.UI.Elements.ElementManager<T>> GetElementManager<T>(string tag)
    where T : new();
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.UI.Parsing.ParserLibrary.GetElementManager_T_(string).T'></a>

`T`

The type of UI element it should return.  
  
This should only be used by the platform that also manages the UI.
#### Parameters

<a name='IdleOfTheAgesRuntime.UI.Parsing.ParserLibrary.GetElementManager_T_(string).tag'></a>

`tag` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The tag to get the parser for.

Implements [GetElementManager&lt;T&gt;(string)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.UI.Parsing.IParserLibrary.GetElementManager--1#IdleOfTheAgesLib_UI_Parsing_IParserLibrary_GetElementManager__1_System_String_ 'IdleOfTheAgesLib.UI.Parsing.IParserLibrary.GetElementManager``1(System.String)')

#### Returns
[IdleOfTheAgesLib.Result&lt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')[IdleOfTheAgesLib.UI.Elements.ElementManager&lt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.UI.Elements.ElementManager-1 'IdleOfTheAgesLib.UI.Elements.ElementManager`1')[T](ParserLibrary.GetElementManager_T_(string)#IdleOfTheAgesRuntime.UI.Parsing.ParserLibrary.GetElementManager_T_(string).T 'IdleOfTheAgesRuntime.UI.Parsing.ParserLibrary.GetElementManager<T>(string).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.UI.Elements.ElementManager-1 'IdleOfTheAgesLib.UI.Elements.ElementManager`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')  
The requested parser.