# Installing package

`Install-Package Urban.NET`

# Simple Setup

```csharp
UrbanService client = new UrbanService();
var data = wait client.Data("word")
```

## To get simple definition for the word use
```csharp
Console.WriteLine(data.List[0].Definition);
```

To find out every data go to: [Data Structure](https://github.com/MCUnderground/Urban.NET/wiki/Data)