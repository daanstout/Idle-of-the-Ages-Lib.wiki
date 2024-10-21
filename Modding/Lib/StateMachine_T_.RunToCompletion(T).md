#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.FSM](IdleOfTheAgesLib.FSM 'IdleOfTheAgesLib.FSM').[StateMachine&lt;T&gt;](StateMachine_T_ 'IdleOfTheAgesLib.FSM.StateMachine<T>')

## StateMachine<T>.RunToCompletion(T) Method

Runs the state machine to completion.

```csharp
public IdleOfTheAgesLib.Result<T> RunToCompletion(T input);
```
#### Parameters

<a name='IdleOfTheAgesLib.FSM.StateMachine_T_.RunToCompletion(T).input'></a>

`input` [T](StateMachine_T_#IdleOfTheAgesLib.FSM.StateMachine_T_.T 'IdleOfTheAgesLib.FSM.StateMachine<T>.T')

The input to the state machine.

#### Returns
[IdleOfTheAgesLib.Result&lt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')[T](StateMachine_T_#IdleOfTheAgesLib.FSM.StateMachine_T_.T 'IdleOfTheAgesLib.FSM.StateMachine<T>.T')[&gt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the state machine ran to completion succesfully, otherwise [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool').