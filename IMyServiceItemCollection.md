```cs
namespace Oiski.School.ParkAndWash_H2_2021
```
```cs
public interface IMyServiceItemCollection<T>
```

### Properties
Access | Type | Name | Description
---|---|---|---|
public | `IReadOnlyList<T>` | Items |

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | `void` | AddServiceItem(`T`) |
public | `bool` | RemoveServiceItem(`T`) |
public | `T` | FindServiceItem(`Predicate<T>`) |
public | `IReadOnlyList<T>` | FindAllServiceItems(`Predicate<T>`) |