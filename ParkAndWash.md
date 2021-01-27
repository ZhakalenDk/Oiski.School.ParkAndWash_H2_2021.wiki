```cs
Oiski.School.ParkAndWash_H2_2021
```
```cs
public sealed class ParkAndWash : IMyServiceHandler
```

### Properties
Access | Type | Name | Description
---|---|---|---|
public static | [ParkAndWash]() | ServiceHandler | Gets the service handler singleton `object`
public | `IReadOnlyList<`[IMyServiceBase]()`>` | Services | The collection of [IMyServiceBase]() `objects`

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | [IMyServiceBase]() | ServiceHandler[`string`] | Returns the first occurence of type [IMyServiceBase]() that matches the specified `string` value
public | `void` | InjectService([IMyServiceBase]()) | Inject a `new` [IMyServiceBase]() into the [IMyServiceHandler]()
public | `bool` | RemoveService([IMyServiceBase]()) | Remove a [IMyServiceBase]() `object` from the [IMyServiceHandler]()
public | `T` | GetServiceAs<`T`>(string) | Get an [IMyServiceBase]() converted to an instance of type `T` and returns the first occurence that matches the `string` value, as an instance of type `T`