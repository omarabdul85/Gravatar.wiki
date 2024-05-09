## How to use

#### Add package
```

dotnet add package Gravatar
```
#### Code
```csharp
using Gravatar;

public class MyClass
{
    public void MyMethod(string email)
    {
        var gravatar = email.ToGravatar();
    }
}
```
