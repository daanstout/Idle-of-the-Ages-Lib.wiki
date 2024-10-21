#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine](IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine').[ParsingInput](ParsingInput 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput')

## ParsingInput.GetCurrentWord(CharactersFlags, char[]) Method

Gets the next word from the HTML.

```csharp
public string GetCurrentWord(IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.CharactersFlags charactersFlags=IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.CharactersFlags.AlphaNumerical, char[]? explicitlyAllowedCharacters=null);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.GetCurrentWord(IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.CharactersFlags,char[]).charactersFlags'></a>

`charactersFlags` [CharactersFlags](CharactersFlags 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.CharactersFlags')

The character types that are allowed.

<a name='IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.GetCurrentWord(IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.CharactersFlags,char[]).explicitlyAllowedCharacters'></a>

`explicitlyAllowedCharacters` [System.Char](https://docs.microsoft.com/en-us/dotnet/api/System.Char 'System.Char')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

Explicitly allowed characters.

#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The next word from the HTML.