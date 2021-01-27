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
public | `IReadOnlyList<`[IMyParkingSpot](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyParkingSpot)`>` | Items

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | NaN | ParkingService() |
public | `void` | AddServiceItem([IMyParkingSpot](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyParkingSpot)) |
public | `bool` | CancelServiceItem<`IDType`>(`IDType`) |
public | [IMyParkingSpot](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyParkingSpot) | FindServiceItem(`Predicate<`[IMyParkingSpot](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyParkingSpot)`>`) |
public | `IReadOnlyList<`[IMyParkingSpot](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyParkingSpot)`>` | FindAllServiceItems (`Predicate<`[IMyParkingSpot](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyParkingSpot)`>`) |
public | `bool` | RemoveServiceItem([IMyParkingSpot](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyParkingSpot)) |
public | [IMyParkingSpot](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyParkingSpot) | RequestServiceItem<`ValueType`>(`ValueType`) |
public | `bool` | ValidateServiceitem<`IDType`>(`IDType`) |
public | `bool` | ChangeServiceID (string _newID) |