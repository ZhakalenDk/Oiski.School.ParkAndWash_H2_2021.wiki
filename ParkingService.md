```cs
namespace Oiski.School.ParkAndWash_H2_2021.Parking
```
```cs
internal class ParkingService : IMyService<IMyParkingSpot>
```

### Properties
Access | Type | Name | Description
---|---|---|---|
public | `string` | ServiceID |
public | `IReadOnlyList<`[IMyParkingSpot]()`>` | Items

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | NaN | ParkingService() |
public | `void` | AddServiceItem([IMyParkingSpot]()) |
public | `bool` | CancelServiceItem<`IDType`>(`IDType`) |
public | [IMyParkingSpot]() | FindServiceItem(`Predicate<`[IMyParkingSpot]()`>`) |
public | `IReadOnlyList<`[IMyParkingSpot]()`>` | FindAllServiceItems (`Predicate<`[IMyParkingSpot]()`>`) |
public | `bool` | RemoveServiceItem([IMyParkingSpot]()) |
public | [IMyParkingSpot]() | RequestServiceItem<`ValueType`>(`ValueType`) |
public | `bool` | ValidateServiceitem<`IDType`>(`IDType`) |
public | `bool` | ChangeServiceID (string _newID) |