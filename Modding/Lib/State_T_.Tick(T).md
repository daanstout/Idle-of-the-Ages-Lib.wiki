#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.FSM](IdleOfTheAgesLib.FSM 'IdleOfTheAgesLib.FSM').[State&lt;T&gt;](State_T_ 'IdleOfTheAgesLib.FSM.State<T>')

## State<T>.Tick(T) Method

Does a tick of the state.  
  
To indicate that the state machine should finish, return the [Instance](FinishState_T_.Instance 'IdleOfTheAgesLib.FSM.FinishState<T>.Instance').

```csharp
public abstract IdleOfTheAgesLib.Result<IdleOfTheAgesLib.FSM.State<T>> Tick(T input);
```
#### Parameters

<a name='IdleOfTheAgesLib.FSM.State_T_.Tick(T).input'></a>

`input` [T](State_T_#IdleOfTheAgesLib.FSM.State_T_.T 'IdleOfTheAgesLib.FSM.State<T>.T')

The input to operate on.

#### Returns
[IdleOfTheAgesLib.Result&lt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')[IdleOfTheAgesLib.FSM.State&lt;](State_T_ 'IdleOfTheAgesLib.FSM.State<T>')[T](State_T_#IdleOfTheAgesLib.FSM.State_T_.T 'IdleOfTheAgesLib.FSM.State<T>.T')[&gt;](State_T_ 'IdleOfTheAgesLib.FSM.State<T>')[&gt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')  
The state that should be operated on next. It can be returned itself to keep operating on the same state.