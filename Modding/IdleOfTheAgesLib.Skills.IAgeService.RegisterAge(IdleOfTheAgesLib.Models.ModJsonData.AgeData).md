#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.Skills](IdleOfTheAgesLib.Skills 'IdleOfTheAgesLib.Skills').[IAgeService](IdleOfTheAgesLib.Skills.IAgeService 'IdleOfTheAgesLib.Skills.IAgeService')

## IAgeService.RegisterAge(AgeData) Method

Registers an age that he player can reach.  
  
If a later age is set to be after the same age as this age, that age will precede this age.  
  
The namespace field will be filled in automatically.

```csharp
IdleOfTheAgesLib.Result RegisterAge(IdleOfTheAgesLib.Models.ModJsonData.AgeData age);
```
#### Parameters

<a name='IdleOfTheAgesLib.Skills.IAgeService.RegisterAge(IdleOfTheAgesLib.Models.ModJsonData.AgeData).age'></a>

`age` [AgeData](IdleOfTheAgesLib.Models.ModJsonData.AgeData 'IdleOfTheAgesLib.Models.ModJsonData.AgeData')

The age to register.

#### Returns
[Result](IdleOfTheAgesLib.Result 'IdleOfTheAgesLib.Result')