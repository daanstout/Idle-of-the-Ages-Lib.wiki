#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine](IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine').[ParsingInput](ParsingInput 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput')

## ParsingInput.Advance(char) Method

Advances to the next character if the current character is equal to [character](ParsingInput.Advance(char)#IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.Advance(char).character 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.Advance(char).character').

```csharp
public bool Advance(char character);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.Advance(char).character'></a>

`character` [System.Char](https://docs.microsoft.com/en-us/dotnet/api/System.Char 'System.Char')

The character the current character needs to be to advance.

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if there are still more characters to process and the current character is equal to the [character](ParsingInput.Advance(char)#IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.Advance(char).character 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.Advance(char).character'),  
            otherwise [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool').