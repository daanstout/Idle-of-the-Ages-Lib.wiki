#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib 'IdleOfTheAgesLib').[IDataLoader](IdleOfTheAgesLib.IDataLoader 'IdleOfTheAgesLib.IDataLoader')

## IDataLoader.LoadData(string[]) Method

Loads in a [ModData](IdleOfTheAgesLib.Models.ModJsonData.ModData 'IdleOfTheAgesLib.Models.ModJsonData.ModData') object from the mod folder.

```csharp
IdleOfTheAgesLib.Result LoadData(params string[] pathSegments);
```
#### Parameters

<a name='IdleOfTheAgesLib.IDataLoader.LoadData(string[]).pathSegments'></a>

`pathSegments` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

The path to the json file.

#### Returns
[Result](IdleOfTheAgesLib.Result 'IdleOfTheAgesLib.Result')