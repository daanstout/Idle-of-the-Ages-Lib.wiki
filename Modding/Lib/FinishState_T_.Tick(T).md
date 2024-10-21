#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.FSM](IdleOfTheAgesLib.FSM 'IdleOfTheAgesLib.FSM').[FinishState&lt;T&gt;](FinishState_T_ 'IdleOfTheAgesLib.FSM.FinishState<T>')

## FinishState<T>.Tick(T) Method

Does a tick of the state.  
  
To indicate that the state machine should finish, return the [Instance](FinishState_T_.Instance 'IdleOfTheAgesLib.FSM.FinishState<T>.Instance').

```csharp
public override IdleOfTheAgesLib.Result<IdleOfTheAgesLib.FSM.State<T>> Tick(T input);
```
#### Parameters

<a name='IdleOfTheAgesLib.FSM.FinishState_T_.Tick(T).input'></a>

`input` [T](FinishState_T_#IdleOfTheAgesLib.FSM.FinishState_T_.T 'IdleOfTheAgesLib.FSM.FinishState<T>.T')

The input to operate on.

#### Returns
[IdleOfTheAgesLib.Result&lt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')[IdleOfTheAgesLib.FSM.State&lt;](State_T_ 'IdleOfTheAgesLib.FSM.State<T>')[T](FinishState_T_#IdleOfTheAgesLib.FSM.FinishState_T_.T 'IdleOfTheAgesLib.FSM.FinishState<T>.T')[&gt;](State_T_ 'IdleOfTheAgesLib.FSM.State<T>')[&gt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')  
The state that should be operated on next. It can be returned itself to keep operating on the same state.