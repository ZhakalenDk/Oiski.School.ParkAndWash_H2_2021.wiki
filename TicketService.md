```cs
namespace Oiski.School.ParkAndWash_H2_2021.Ticketing
```
```cs
internal class TicketService : IMyService<IMyTicket>
```

### Properties
Access | Type | Name | Description
---|---|---|---|
public | `string` | ServiceID |
public | `IReadOnlyList<`[IMyTicket]()`>` | Items

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | NaN | TicketService () |
public | `void` | AddServiceItem([IMyTicket]()) |
public | `bool` | CancelServiceItem<`IDType`>(`IDType`) |
public | [IMyTicket]() | FindServiceItem(`Predicate<`[IMyTicket]()`>`) |
public | `IReadOnlyList<`[IMyTicket]()`>` | FindAllServiceItems(`Predicate<`[IMyTicket]()`>`) |
public | `bool` | RemoveServiceItem([IMyTicket]()) |
public | [IMyTicket]() | RequestServiceItem<`ValueType`>(`ValueType`) |
public | `bool` | ValidateServiceitem<`IDType`>(`IDType`) |
public | `bool` | ChangeServiceID(`string`) |