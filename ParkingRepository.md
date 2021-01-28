```cs
namespace Oiski.School.ParkAndWash_H2_2021.Parking
```
```cs
public sealed class ParkingRepository : IMyRepository<IMyParkingSpot>
```

### Fields
Access | Type | Name | Description
---|---|---|---|
private | `string` | filePath

### Properties
Access | Type | Name | Description
---|---|---|---|
public static | [ParkingRepository](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/ParkingRepository) | Link

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
private | NaN | [ParkingRepository](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/ParkingRepository)() |
public | `bool` | DeleteData<`IDType`>(`IDType`) |
public | [IMyParkingSpot](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/ParkingSpot) | GetDataByIdentifier<`IDType`>(`IDType`) |
public | `IEnumerable<`[IMyParkingSpot](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/ParkingSpot)`>` | GetEnumerable() |
public | `bool` | InsertData([IMyParkingSpot](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/ParkingSpot)) |
public | `bool` | UpdateData([IMyParkingSpot](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/ParkingSpot)) |