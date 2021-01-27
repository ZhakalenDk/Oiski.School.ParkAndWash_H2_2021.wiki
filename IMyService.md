```cs
namespace Oiski.School.ParkAndWash_H2_2021
```
```cs
public interface IMyService<T> : IMyServiceBase, IMyServiceItemCollection<T>
```

### Properties
Access | Type | Name | Description
---|---|---|---|

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | `T` | RequestServiceItem<`ValueType`>(`ValueType`) |
public | `bool` | CancelServiceItem<`IDType`>(`IDType`) |
public | `bool`| ValidateServiceitem<`IDType`>(`IDType`) |