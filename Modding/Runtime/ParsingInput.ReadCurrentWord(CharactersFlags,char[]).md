#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine](IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine').[ParsingInput](ParsingInput 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput')

## ParsingInput.ReadCurrentWord(CharactersFlags, char[]) Method

Reads the next word from the HTML, and moves towards the next character.

```csharp
public string ReadCurrentWord(IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.CharactersFlags charactersFlags=IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.CharactersFlags.AlphaNumerical, char[]? explicitlyAllowedCharacters=null);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.ReadCurrentWord(IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.CharactersFlags,char[]).charactersFlags'></a>

`charactersFlags` [CharactersFlags](CharactersFlags 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.CharactersFlags')

The character types that are allowed.

<a name='IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.ReadCurrentWord(IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.CharactersFlags,char[]).explicitlyAllowedCharacters'></a>

`explicitlyAllowedCharacters` [System.Char](https://docs.microsoft.com/en-us/dotnet/api/System.Char 'System.Char')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

Explicitly allowed characters.

#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The next word from the HTML.