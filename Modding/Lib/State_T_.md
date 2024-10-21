#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.FSM](IdleOfTheAgesLib.FSM 'IdleOfTheAgesLib.FSM')

## State<T> Class

Represents a state within the state machine.

```csharp
public abstract class State<T>
```
#### Type parameters

<a name='IdleOfTheAgesLib.FSM.State_T_.T'></a>

`T`

The type of the context data the state operates on.

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; State<T>

Derived  
&#8627; [FinishState&lt;T&gt;](FinishState_T_ 'IdleOfTheAgesLib.FSM.FinishState<T>')

| Methods | |
| :--- | :--- |
| [Finish()](State_T_.Finish() 'IdleOfTheAgesLib.FSM.State<T>.Finish()') | Call this to indicate that the state machine should finish execution. |
| [Tick(T)](State_T_.Tick(T) 'IdleOfTheAgesLib.FSM.State<T>.Tick(T)') | Does a tick of the state.<br/><br/><br/>To indicate that the state machine should finish, return the [Instance](FinishState_T_.Instance 'IdleOfTheAgesLib.FSM.FinishState<T>.Instance'). |
