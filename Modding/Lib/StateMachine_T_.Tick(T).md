#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.FSM](IdleOfTheAgesLib.FSM 'IdleOfTheAgesLib.FSM').[StateMachine&lt;T&gt;](StateMachine_T_ 'IdleOfTheAgesLib.FSM.StateMachine<T>')

## StateMachine<T>.Tick(T) Method

Does a tick of the state machine.  
  
To indicate that the state machine should finish, return the [Instance](FinishState_T_.Instance 'IdleOfTheAgesLib.FSM.FinishState<T>.Instance').

```csharp
public virtual IdleOfTheAgesLib.Result<IdleOfTheAgesLib.FSM.StateMachineResult> Tick(T input);
```
#### Parameters

<a name='IdleOfTheAgesLib.FSM.StateMachine_T_.Tick(T).input'></a>

`input` [T](StateMachine_T_#IdleOfTheAgesLib.FSM.StateMachine_T_.T 'IdleOfTheAgesLib.FSM.StateMachine<T>.T')

The input to operate on.

#### Returns
[IdleOfTheAgesLib.Result&lt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')[StateMachineResult](StateMachineResult 'IdleOfTheAgesLib.FSM.StateMachineResult')[&gt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the operation was succesful, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if not.