#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection.md 'IdleOfTheAgesLib.DependencyInjection')

## IResolver Interface

A resolver to resolve a dependency to an instance.

```csharp
public interface IResolver
```

Derived  
&#8627; [IResolver&lt;TType&gt;](IdleOfTheAgesLib.DependencyInjection.IResolver_TType_.md 'IdleOfTheAgesLib.DependencyInjection.IResolver<TType>')

| Properties | |
| :--- | :--- |
| [Factory](IdleOfTheAgesLib.DependencyInjection.IResolver.Factory.md 'IdleOfTheAgesLib.DependencyInjection.IResolver.Factory') | A factory that can be used to resolve the instance. |
| [IsSingleton](IdleOfTheAgesLib.DependencyInjection.IResolver.IsSingleton.md 'IdleOfTheAgesLib.DependencyInjection.IResolver.IsSingleton') | A boolean that indicates whether or not the target is a singleton. |

| Methods | |
| :--- | :--- |
| [Resolve(IServiceLibrary)](IdleOfTheAgesLib.DependencyInjection.IResolver.Resolve(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary).md 'IdleOfTheAgesLib.DependencyInjection.IResolver.Resolve(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary)') | Resolves the dependency to the instance, creating a new one if one doesn't exist yet. |
| [SetInstanceType(Type)](IdleOfTheAgesLib.DependencyInjection.IResolver.SetInstanceType(System.Type).md 'IdleOfTheAgesLib.DependencyInjection.IResolver.SetInstanceType(System.Type)') | Sets the type created instances should be. |
| [ToInstance(object)](IdleOfTheAgesLib.DependencyInjection.IResolver.ToInstance(object).md 'IdleOfTheAgesLib.DependencyInjection.IResolver.ToInstance(object)') | Sets the instance this resolver should use. |
