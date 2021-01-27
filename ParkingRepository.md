```cs
namespace Oiski.School.ParkAndWash_H2_2021.Parking
```
```cs
public sealed class ParkingRepository : IMyRepository<IMyParkingSpot>
```

### Properties
Access | Type | Name | Description
---|---|---|---|

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | `bool` | DeleteData<`IDType`>(`IDType`) |
public | [IMyParkingSpot]() | GetDataByIdentifier<`IDType`>(`IDType`) |
public | `IEnumerable<`[IMyParkingSpot]()`>` | GetEnumerable() |
public | `bool` | InsertData([IMyParkingSpot]()) |
public | `bool` | UpdateData([IMyParkingSpot]()) |