#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib.md 'IdleOfTheAgesLib').[IMod](IdleOfTheAgesLib.IMod.md 'IdleOfTheAgesLib.IMod')

## IMod.ModLoaded(IServiceLibrary) Method

This function is called directly after the mod has been loaded.  
  
Keep in mind that mod loading in general is still in progress.

```csharp
void ModLoaded(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary serviceLibrary);
```
#### Parameters

<a name='IdleOfTheAgesLib.IMod.ModLoaded(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary).serviceLibrary'></a>

`serviceLibrary` [IServiceLibrary](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.md 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary')

The service library for this mod.