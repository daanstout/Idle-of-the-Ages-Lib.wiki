#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection.md 'IdleOfTheAgesLib.DependencyInjection')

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

Implements [IResolver](IdleOfTheAgesLib.DependencyInjection.IResolver.md 'IdleOfTheAgesLib.DependencyInjection.IResolver')

| Methods | |
| :--- | :--- |
| [Resolve(IServiceLibrary)](IdleOfTheAgesLib.DependencyInjection.IResolver_TType_.Resolve(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary).md 'IdleOfTheAgesLib.DependencyInjection.IResolver<TType>.Resolve(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary)') | Resolves the dependency to the instance, creating a new one if one doesn't exist yet. |
