```cs
namespace Oiski.School.ParkAndWash_H2_2021
```
```cs
public interface IMyServiceHandler
```

### Properties
Access | Type | Name | Description
---|---|---|---|
public | `IReadOnlyList<`[IMyServiceBase]()`>` | Services |

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | [IMyServiceBase]() | [IMyServiceHandler]()[`string`] |
public | `void` | InjectService([IMyServiceBase]()) |
public | `bool` | RemoveService([IMyServiceBase]()) |
public | `T` | GetServiceAs<`T`>(`string`) |