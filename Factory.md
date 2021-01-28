```cs
namespace Oiski.School.ParkAndWash_H2_2021
```
```cs
public static class Factory
```

### Properties
Access | Type | Name | Description
---|---|---|---|

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public static | [IMyService](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyService) | CreateParkingService() |
public static | [IMyService](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyService) | CreateTicketService() |
public static | [IMyParkingSpot](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyParkingSpot) | CreateParkingSpot([SpotType](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/SpotType)) |
internal static | [IMyParkingSpot](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyParkingSpot) | CreateDefaultParkingSpot() | 
public static | [IMyTicket](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyTicket) | CreateTicket(`int`,`decimal`) |
internal static | [IMyTicket](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyTicket) | CreateDefaultTicket() |