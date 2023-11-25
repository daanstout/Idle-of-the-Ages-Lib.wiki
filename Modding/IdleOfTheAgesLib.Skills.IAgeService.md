#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.Skills](IdleOfTheAgesLib.Skills.md 'IdleOfTheAgesLib.Skills')

## IAgeService Interface

A service that holds all the ages that exist.

```csharp
public interface IAgeService
```

| Methods | |
| :--- | :--- |
| [RegisterAge(AgeData)](IdleOfTheAgesLib.Skills.IAgeService.RegisterAge(IdleOfTheAgesLib.Models.ModJsonData.AgeData).md 'IdleOfTheAgesLib.Skills.IAgeService.RegisterAge(IdleOfTheAgesLib.Models.ModJsonData.AgeData)') | Registers an age that he player can reach.<br/><br/><br/>If a later age is set to be after the same age as this age, that age will precede this age.<br/><br/>The namespace field will be filled in automatically. |
