#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection.md 'IdleOfTheAgesLib.DependencyInjection').[CyclicalDependencyException](IdleOfTheAgesLib.DependencyInjection.CyclicalDependencyException.md 'IdleOfTheAgesLib.DependencyInjection.CyclicalDependencyException')

## CyclicalDependencyException(SerializationInfo, StreamingContext) Constructor

Initializes a new instance of the [CyclicalDependencyException](IdleOfTheAgesLib.DependencyInjection.CyclicalDependencyException.md 'IdleOfTheAgesLib.DependencyInjection.CyclicalDependencyException') class with serialized data.

```csharp
protected CyclicalDependencyException(System.Runtime.Serialization.SerializationInfo info, System.Runtime.Serialization.StreamingContext context);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.CyclicalDependencyException.CyclicalDependencyException(System.Runtime.Serialization.SerializationInfo,System.Runtime.Serialization.StreamingContext).info'></a>

`info` [System.Runtime.Serialization.SerializationInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Runtime.Serialization.SerializationInfo 'System.Runtime.Serialization.SerializationInfo')

The System.Runtime.Serialization.SerializationInfo that holds the serialized  
            object data about the exception being thrown.

<a name='IdleOfTheAgesLib.DependencyInjection.CyclicalDependencyException.CyclicalDependencyException(System.Runtime.Serialization.SerializationInfo,System.Runtime.Serialization.StreamingContext).context'></a>

`context` [System.Runtime.Serialization.StreamingContext](https://docs.microsoft.com/en-us/dotnet/api/System.Runtime.Serialization.StreamingContext 'System.Runtime.Serialization.StreamingContext')

The System.Runtime.Serialization.StreamingContext that contains contextual information  
            about the source or destination.

#### Exceptions

[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
info is null.

[System.Runtime.Serialization.SerializationException](https://docs.microsoft.com/en-us/dotnet/api/System.Runtime.Serialization.SerializationException 'System.Runtime.Serialization.SerializationException')  
The class name is null or [System.Exception.HResult](https://docs.microsoft.com/en-us/dotnet/api/System.Exception.HResult 'System.Exception.HResult') is zero (0).