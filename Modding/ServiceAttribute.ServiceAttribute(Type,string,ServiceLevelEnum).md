#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib 'IdleOfTheAgesLib').[ServiceAttribute](ServiceAttribute 'IdleOfTheAgesLib.ServiceAttribute')

## ServiceAttribute(Type, string, ServiceLevelEnum) Constructor

Initializes a new instance of the [ServiceAttribute](ServiceAttribute 'IdleOfTheAgesLib.ServiceAttribute') class.

```csharp
public ServiceAttribute(System.Type interfaceType, string? key=null, IdleOfTheAgesLib.ServiceAttribute.ServiceLevelEnum serviceLevel=IdleOfTheAgesLib.ServiceAttribute.ServiceLevelEnum.Private);
```
#### Parameters

<a name='IdleOfTheAgesLib.ServiceAttribute.ServiceAttribute(System.Type,string,IdleOfTheAgesLib.ServiceAttribute.ServiceLevelEnum).interfaceType'></a>

`interfaceType` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The Type of the interface the service is implemting.

<a name='IdleOfTheAgesLib.ServiceAttribute.ServiceAttribute(System.Type,string,IdleOfTheAgesLib.ServiceAttribute.ServiceLevelEnum).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key for identifying the service.

<a name='IdleOfTheAgesLib.ServiceAttribute.ServiceAttribute(System.Type,string,IdleOfTheAgesLib.ServiceAttribute.ServiceLevelEnum).serviceLevel'></a>

`serviceLevel` [ServiceLevelEnum](ServiceAttribute.ServiceLevelEnum 'IdleOfTheAgesLib.ServiceAttribute.ServiceLevelEnum')

Whether the service is public or private.