#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.Skills](IdleOfTheAgesLib.Skills.md 'IdleOfTheAgesLib.Skills').[ISkillService](IdleOfTheAgesLib.Skills.ISkillService.md 'IdleOfTheAgesLib.Skills.ISkillService')

## ISkillService.GetSkills() Method

Gets all skills currently registered in the game.

```csharp
IdleOfTheAgesLib.Result<System.Collections.Generic.IReadOnlyCollection<IdleOfTheAgesLib.Skills.SkillImplementation>> GetSkills();
```

#### Returns
[IdleOfTheAgesLib.Result&lt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')[System.Collections.Generic.IReadOnlyCollection&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyCollection-1 'System.Collections.Generic.IReadOnlyCollection`1')[SkillImplementation](IdleOfTheAgesLib.Skills.SkillImplementation.md 'IdleOfTheAgesLib.Skills.SkillImplementation')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyCollection-1 'System.Collections.Generic.IReadOnlyCollection`1')[&gt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')  
The skills currently registered in the game.