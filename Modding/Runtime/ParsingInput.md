#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine](IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine')

## ParsingInput Class

Contains the input being parsed.

```csharp
public class ParsingInput
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ParsingInput

| Constructors | |
| :--- | :--- |
| [ParsingInput(string)](ParsingInput.ParsingInput(string) 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.ParsingInput(string)') | Initializes a new instance of the [ParsingInput](ParsingInput 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput') class. |

| Properties | |
| :--- | :--- |
| [CurrentCharacterIndex](ParsingInput.CurrentCharacterIndex 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.CurrentCharacterIndex') | Gets or sets the current character index that is being parsed. |
| [CurrentLineCharacter](ParsingInput.CurrentLineCharacter 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.CurrentLineCharacter') | Gets the current character that is being parsed. |
| [Input](ParsingInput.Input 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.Input') | Gets the HTML to parse. |
| [IsFinished](ParsingInput.IsFinished 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.IsFinished') | Gets a value indicating whether the current line has finished being parsed. |

| Methods | |
| :--- | :--- |
| [Advance()](ParsingInput.Advance() 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.Advance()') | Advances to the next character. |
| [Advance(char)](ParsingInput.Advance(char) 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.Advance(char)') | Advances to the next character if the current character is equal to [character](ParsingInput.Advance(char)#IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.Advance(char).character 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.Advance(char).character'). |
| [GetCurrentChar()](ParsingInput.GetCurrentChar() 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.GetCurrentChar()') | Gets the current character. |
| [GetCurrentWord(CharactersFlags, char[])](ParsingInput.GetCurrentWord(CharactersFlags,char[]) 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.GetCurrentWord(IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.CharactersFlags, char[])') | Gets the next word from the HTML. |
| [ReadCurrentChar()](ParsingInput.ReadCurrentChar() 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.ReadCurrentChar()') | Reads the current character, and moving towards the next character. |
| [ReadCurrentWord(CharactersFlags, char[])](ParsingInput.ReadCurrentWord(CharactersFlags,char[]) 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.ReadCurrentWord(IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.CharactersFlags, char[])') | Reads the next word from the HTML, and moves towards the next character. |
| [SkipWhiteSpace()](ParsingInput.SkipWhiteSpace() 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParsingInput.SkipWhiteSpace()') | Skips characters until a non-whitespace character is encountered. |
