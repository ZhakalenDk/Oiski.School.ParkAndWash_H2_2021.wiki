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
public static | [IMyService]() | CreateParkingService() |
public static | [IMyService]() | CreateTicketService() |
public static | [IMyParkingSpot]() | CreateParkingSpot(`SpotType`) |
public static | [IMyTicket]() | CreateTicket(`int`,`decimal`) |