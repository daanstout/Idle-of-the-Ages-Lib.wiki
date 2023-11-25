#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection.md 'IdleOfTheAgesLib.DependencyInjection').[IResolver](IdleOfTheAgesLib.DependencyInjection.IResolver.md 'IdleOfTheAgesLib.DependencyInjection.IResolver')

## IResolver.Resolve(IServiceLibrary) Method

Resolves the dependency to the instance, creating a new one if one doesn't exist yet.

```csharp
object Resolve(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary serviceLibrary);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IResolver.Resolve(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary).serviceLibrary'></a>

`serviceLibrary` [IServiceLibrary](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.md 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary')

The [IServiceLibrary](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.md 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary') to obtain the dependencies from.

#### Returns
[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
An instance of the dependency.