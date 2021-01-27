```cs
namespace Oiski.School.ParkAndWash_H2_2021
```
```cs
public interface IMyServiceHandler
```

### Properties
Access | Type | Name | Description
---|---|---|---|
public | `IReadOnlyList<`[IMyServiceBase](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyServiceBase)`>` | Services |

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | [IMyServiceBase](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyServiceBase) | [IMyServiceHandler](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyServiceHandler)[`string`] |
public | `void` | InjectService([IMyServiceBase](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyServiceBase)) |
public | `bool` | RemoveService([IMyServiceBase](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyServiceBase)) |
public | `T` | GetServiceAs<`T`>(`string`) |