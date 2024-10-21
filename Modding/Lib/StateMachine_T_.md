#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.FSM](IdleOfTheAgesLib.FSM 'IdleOfTheAgesLib.FSM')

## StateMachine<T> Class

A state machine that can be used to act based on input.

```csharp
public class StateMachine<T>
```
#### Type parameters

<a name='IdleOfTheAgesLib.FSM.StateMachine_T_.T'></a>

`T`

The type of the context data the state machine operates on.

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; StateMachine<T>

| Constructors | |
| :--- | :--- |
| [StateMachine(State&lt;T&gt;)](StateMachine_T_.StateMachine(State_T_) 'IdleOfTheAgesLib.FSM.StateMachine<T>.StateMachine(IdleOfTheAgesLib.FSM.State<T>)') | Initializes a new instance of the [StateMachine&lt;T&gt;](StateMachine_T_ 'IdleOfTheAgesLib.FSM.StateMachine<T>') class. |

| Methods | |
| :--- | :--- |
| [RunToCompletion(T)](StateMachine_T_.RunToCompletion(T) 'IdleOfTheAgesLib.FSM.StateMachine<T>.RunToCompletion(T)') | Runs the state machine to completion. |
| [Tick(T)](StateMachine_T_.Tick(T) 'IdleOfTheAgesLib.FSM.StateMachine<T>.Tick(T)') | Does a tick of the state machine.<br/><br/><br/>To indicate that the state machine should finish, return the [Instance](FinishState_T_.Instance 'IdleOfTheAgesLib.FSM.FinishState<T>.Instance'). |
