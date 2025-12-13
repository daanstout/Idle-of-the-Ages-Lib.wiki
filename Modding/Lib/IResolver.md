#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.DependencyInjection](IdleOfTheAgesLib.DependencyInjection 'IdleOfTheAgesLib\.DependencyInjection')

## IResolver Interface

A resolver to resolve a dependency to an instance\.

```csharp
public interface IResolver
```

Derived  
&#8627; [IResolver&lt;TType&gt;](IResolver_TType_ 'IdleOfTheAgesLib\.DependencyInjection\.IResolver\<TType\>')

| Properties | |
| :--- | :--- |
| [Factory](IResolver.Factory 'IdleOfTheAgesLib\.DependencyInjection\.IResolver\.Factory') | Gets or sets a factory that can be used to resolve the instance\. |
| [IsSingleton](IResolver.IsSingleton 'IdleOfTheAgesLib\.DependencyInjection\.IResolver\.IsSingleton') | Gets or sets a value indicating whether a boolean that indicates whether or not the target is a singleton\. |

| Methods | |
| :--- | :--- |
| [Resolve\(IServiceLibrary\)](IResolver.Resolve(IServiceLibrary) 'IdleOfTheAgesLib\.DependencyInjection\.IResolver\.Resolve\(IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\)') | Resolves the dependency to the instance, creating a new one if one doesn't exist yet\. |
| [SetInstanceType\(Type\)](IResolver.SetInstanceType(Type) 'IdleOfTheAgesLib\.DependencyInjection\.IResolver\.SetInstanceType\(System\.Type\)') | Sets the type created instances should be\. |
| [ToInstance\(object\)](IResolver.ToInstance(object) 'IdleOfTheAgesLib\.DependencyInjection\.IResolver\.ToInstance\(object\)') | Sets the instance this resolver should use\. |
