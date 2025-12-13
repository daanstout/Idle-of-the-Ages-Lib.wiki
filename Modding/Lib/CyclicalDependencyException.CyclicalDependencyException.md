#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.DependencyInjection](IdleOfTheAgesLib.DependencyInjection 'IdleOfTheAgesLib\.DependencyInjection').[CyclicalDependencyException](CyclicalDependencyException 'IdleOfTheAgesLib\.DependencyInjection\.CyclicalDependencyException')

## CyclicalDependencyException Constructors

| Overloads | |
| :--- | :--- |
| [CyclicalDependencyException\(\)](CyclicalDependencyException.CyclicalDependencyException#IdleOfTheAgesLib.DependencyInjection.CyclicalDependencyException.CyclicalDependencyException() 'IdleOfTheAgesLib\.DependencyInjection\.CyclicalDependencyException\.CyclicalDependencyException\(\)') | Initializes a new instance of the [CyclicalDependencyException](CyclicalDependencyException 'IdleOfTheAgesLib\.DependencyInjection\.CyclicalDependencyException') class\. |
| [CyclicalDependencyException\(string\)](CyclicalDependencyException.CyclicalDependencyException#IdleOfTheAgesLib.DependencyInjection.CyclicalDependencyException.CyclicalDependencyException(string) 'IdleOfTheAgesLib\.DependencyInjection\.CyclicalDependencyException\.CyclicalDependencyException\(string\)') | Initializes a new instance of the [CyclicalDependencyException](CyclicalDependencyException 'IdleOfTheAgesLib\.DependencyInjection\.CyclicalDependencyException') class\. with a specified error message\. |
| [CyclicalDependencyException\(string, Exception\)](CyclicalDependencyException.CyclicalDependencyException#IdleOfTheAgesLib.DependencyInjection.CyclicalDependencyException.CyclicalDependencyException(string,System.Exception) 'IdleOfTheAgesLib\.DependencyInjection\.CyclicalDependencyException\.CyclicalDependencyException\(string, System\.Exception\)') | Initializes a new instance of the [CyclicalDependencyException](CyclicalDependencyException 'IdleOfTheAgesLib\.DependencyInjection\.CyclicalDependencyException') class with a specified error\. message and a reference to the inner exception that is the cause of this exception\. |

<a name='IdleOfTheAgesLib.DependencyInjection.CyclicalDependencyException.CyclicalDependencyException()'></a>

## CyclicalDependencyException\(\) Constructor

Initializes a new instance of the [CyclicalDependencyException](CyclicalDependencyException 'IdleOfTheAgesLib\.DependencyInjection\.CyclicalDependencyException') class\.

```csharp
public CyclicalDependencyException();
```

<a name='IdleOfTheAgesLib.DependencyInjection.CyclicalDependencyException.CyclicalDependencyException(string)'></a>

## CyclicalDependencyException\(string\) Constructor

Initializes a new instance of the [CyclicalDependencyException](CyclicalDependencyException 'IdleOfTheAgesLib\.DependencyInjection\.CyclicalDependencyException') class\.
with a specified error message\.

```csharp
public CyclicalDependencyException(string message);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.CyclicalDependencyException.CyclicalDependencyException(string).message'></a>

`message` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The message that describes the error\.

<a name='IdleOfTheAgesLib.DependencyInjection.CyclicalDependencyException.CyclicalDependencyException(string,System.Exception)'></a>

## CyclicalDependencyException\(string, Exception\) Constructor

Initializes a new instance of the [CyclicalDependencyException](CyclicalDependencyException 'IdleOfTheAgesLib\.DependencyInjection\.CyclicalDependencyException') class with a specified error\.
message and a reference to the inner exception that is the cause of this exception\.

```csharp
public CyclicalDependencyException(string message, System.Exception? innerException);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.CyclicalDependencyException.CyclicalDependencyException(string,System.Exception).message'></a>

`message` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The error message that explains the reason for the exception\.

<a name='IdleOfTheAgesLib.DependencyInjection.CyclicalDependencyException.CyclicalDependencyException(string,System.Exception).innerException'></a>

`innerException` [System\.Exception](https://learn.microsoft.com/en-us/dotnet/api/system.exception 'System\.Exception')

The exception that is the cause of the current exception, or a null reference
            \(Nothing in Visual Basic\) if no inner exception is specified\.