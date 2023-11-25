#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection.md 'IdleOfTheAgesLib.DependencyInjection').[IResolver&lt;TType&gt;](IdleOfTheAgesLib.DependencyInjection.IResolver_TType_.md 'IdleOfTheAgesLib.DependencyInjection.IResolver<TType>')

## IResolver<TType>.Resolve(IServiceLibrary) Method

Resolves the dependency to the instance, creating a new one if one doesn't exist yet.

```csharp
TType Resolve(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary serviceLibrary);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IResolver_TType_.Resolve(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary).serviceLibrary'></a>

`serviceLibrary` [IServiceLibrary](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.md 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary')

The [IServiceLibrary](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.md 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary') to obtain the dependencies from.

Implements [Resolve(IServiceLibrary)](IdleOfTheAgesLib.DependencyInjection.IResolver.Resolve(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary).md 'IdleOfTheAgesLib.DependencyInjection.IResolver.Resolve(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary)')

#### Returns
[TType](IdleOfTheAgesLib.DependencyInjection.IResolver_TType_.md#IdleOfTheAgesLib.DependencyInjection.IResolver_TType_.TType 'IdleOfTheAgesLib.DependencyInjection.IResolver<TType>.TType')  
An instance of the dependency.