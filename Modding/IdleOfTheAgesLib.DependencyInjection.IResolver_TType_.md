#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection 'IdleOfTheAgesLib.DependencyInjection')

## IResolver<TType> Interface

A resolver to resolve a dependency to an instance.

```csharp
public interface IResolver<TType> :
IdleOfTheAgesLib.DependencyInjection.IResolver
    where TType : class
```
#### Type parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IResolver_TType_.TType'></a>

`TType`

Implements [IResolver](IdleOfTheAgesLib.DependencyInjection.IResolver 'IdleOfTheAgesLib.DependencyInjection.IResolver')

| Methods | |
| :--- | :--- |
| [Resolve(IServiceLibrary)](IdleOfTheAgesLib.DependencyInjection.IResolver_TType_.Resolve(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary) 'IdleOfTheAgesLib.DependencyInjection.IResolver<TType>.Resolve(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary)') | Resolves the dependency to the instance, creating a new one if one doesn't exist yet. |
