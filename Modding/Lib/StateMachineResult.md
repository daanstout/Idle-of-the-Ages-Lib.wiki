#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.FSM](IdleOfTheAgesLib.FSM 'IdleOfTheAgesLib.FSM')

## StateMachineResult Enum

Values that the state machine returns to indicate the current state of running the state machine.

```csharp
public enum StateMachineResult
```
### Fields

<a name='IdleOfTheAgesLib.FSM.StateMachineResult.Failed'></a>

`Failed` 2

The state machine has failed somewhere along the way.

<a name='IdleOfTheAgesLib.FSM.StateMachineResult.Finished'></a>

`Finished` 3

The state machine has finished.

<a name='IdleOfTheAgesLib.FSM.StateMachineResult.InProgress'></a>

`InProgress` 1

The state machine is currently in progress.

<a name='IdleOfTheAgesLib.FSM.StateMachineResult.None'></a>

`None` 0

Default state.