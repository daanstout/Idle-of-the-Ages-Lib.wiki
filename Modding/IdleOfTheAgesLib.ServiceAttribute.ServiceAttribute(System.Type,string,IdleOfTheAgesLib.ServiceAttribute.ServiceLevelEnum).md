#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib.md 'IdleOfTheAgesLib').[ServiceAttribute](IdleOfTheAgesLib.ServiceAttribute.md 'IdleOfTheAgesLib.ServiceAttribute')

## ServiceAttribute(Type, string, ServiceLevelEnum) Constructor

Instantiates a new Service Attribute.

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

`serviceLevel` [ServiceLevelEnum](IdleOfTheAgesLib.ServiceAttribute.ServiceLevelEnum.md 'IdleOfTheAgesLib.ServiceAttribute.ServiceLevelEnum')

Whether the service is public or private.