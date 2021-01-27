```cs
namespace Oiski.School.ParkAndWash_H2_2021.Ticketing
```
```cs
public sealed class TicketRepository : IMyRepository<IMyTicket>
```

### Properties
Access | Type | Name | Description
---|---|---|---|


### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | `bool` | DeleteData<IDType>(`IDType`) |
public | [IMyTicket]() | GetDataByIdentifier<`IDType`>(`IDType`) |
public | `IEnumerable<`[IMyTicket]()`>` | GetEnumerable() |
public | `bool` | InsertData([MyTicket]()) |
public | `bool` | UpdateData([IMyTicket]()) |