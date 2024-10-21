#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.FSM](IdleOfTheAgesLib.FSM 'IdleOfTheAgesLib.FSM')

## FinishState<T> Class

A state that indicates that the state machine is finished.

```csharp
public class FinishState<T> : IdleOfTheAgesLib.FSM.State<T>
```
#### Type parameters

<a name='IdleOfTheAgesLib.FSM.FinishState_T_.T'></a>

`T`

The type of the context data the state operates on.

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [IdleOfTheAgesLib.FSM.State&lt;](State_T_ 'IdleOfTheAgesLib.FSM.State<T>')[T](FinishState_T_#IdleOfTheAgesLib.FSM.FinishState_T_.T 'IdleOfTheAgesLib.FSM.FinishState<T>.T')[&gt;](State_T_ 'IdleOfTheAgesLib.FSM.State<T>') &#129106; FinishState<T>

| Properties | |
| :--- | :--- |
| [Instance](FinishState_T_.Instance 'IdleOfTheAgesLib.FSM.FinishState<T>.Instance') | Gets a static instance to use. |

| Methods | |
| :--- | :--- |
| [Tick(T)](FinishState_T_.Tick(T) 'IdleOfTheAgesLib.FSM.FinishState<T>.Tick(T)') | Does a tick of the state.<br/><br/><br/>To indicate that the state machine should finish, return the [Instance](FinishState_T_.Instance 'IdleOfTheAgesLib.FSM.FinishState<T>.Instance'). |
