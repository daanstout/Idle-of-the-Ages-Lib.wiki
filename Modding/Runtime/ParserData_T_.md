#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine](IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine')

## ParserData<T> Class

Contains the state of the parser.

```csharp
public class ParserData<T>
    where T : IdleOfTheAgesLib.UI.Parsing.Trees.Node<T>, new()
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParserData_T_.T'></a>

`T`

The type of node being parsed.

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ParserData<T>

| Constructors | |
| :--- | :--- |
| [ParserData(string)](ParserData_T_.ParserData(string) 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParserData<T>.ParserData(string)') | Initializes a new instance of the [ParserData&lt;T&gt;](ParserData_T_ 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParserData<T>') class. |

| Properties | |
| :--- | :--- |
| [CloseNodeWhenFinished](ParserData_T_.CloseNodeWhenFinished 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParserData<T>.CloseNodeWhenFinished') | Gets or sets a value indicating whether the [CurrentNode](ParserData_T_.CurrentNode 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParserData<T>.CurrentNode') should be closed when the current tag is finished parsing. |
| [CurrentNode](ParserData_T_.CurrentNode 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParserData<T>.CurrentNode') | Gets or sets the current node that is being parsed. |
| [ParsingInput](ParserData_T_.ParsingInput 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParserData<T>.ParsingInput') | Gets the parsing input to the parser. |
| [RootNode](ParserData_T_.RootNode 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParserData<T>.RootNode') | Gets the root node of the parsed HTML. |
| [StateToReturnTo](ParserData_T_.StateToReturnTo 'IdleOfTheAgesRuntime.UI.Parsing.ParserStateMachine.ParserData<T>.StateToReturnTo') | Gets or sets the state to return to when finishing certain tasks. |
