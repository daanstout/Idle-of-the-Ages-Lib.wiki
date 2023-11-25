#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib 'IdleOfTheAgesLib').[IMod](IdleOfTheAgesLib.IMod 'IdleOfTheAgesLib.IMod')

## IMod.ModLoaded(IServiceLibrary) Method

This function is called directly after the mod has been loaded.  
  
Keep in mind that mod loading in general is still in progress.

```csharp
void ModLoaded(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary serviceLibrary);
```
#### Parameters

<a name='IdleOfTheAgesLib.IMod.ModLoaded(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary).serviceLibrary'></a>

`serviceLibrary` [IServiceLibrary](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary')

The service library for this mod.