#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.DependencyInjection](IdleOfTheAgesLib.DependencyInjection 'IdleOfTheAgesLib\.DependencyInjection').[IResolver](IResolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver')

## IResolver\.Resolve\(IServiceLibrary\) Method

Resolves the dependency to the instance, creating a new one if one doesn't exist yet\.

```csharp
object Resolve(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary serviceLibrary);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IResolver.Resolve(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary).serviceLibrary'></a>

`serviceLibrary` [IServiceLibrary](IServiceLibrary 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary')

The [IServiceLibrary](IServiceLibrary 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary') to obtain the dependencies from\.

#### Returns
[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')  
An instance of the dependency\.