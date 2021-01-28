```cs
Oiski.School.ParkAndWash_H2_2021
```
```cs
public sealed class ParkAndWash : IMyServiceHandler
```

### Properties
Access | Type | Name | Description
---|---|---|---|
public static | [ParkAndWash](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/ParkAndWash) | ServiceHandler | Gets the service handler singleton `object`
public | `IReadOnlyList<`[IMyServiceBase](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyServiceBase)`>` | Services | The collection of [IMyServiceBase](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyServiceBase) `objects`

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | [IMyServiceBase](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyServiceBase) | ServiceHandler[`string`] | Returns the first occurence of type [IMyServiceBase](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyServiceBase) that matches the specified `string` value
public | `void` | InjectService([IMyServiceBase](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyServiceBase)) | Inject a `new` [IMyServiceBase](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyServiceBase) into the [IMyServiceHandler](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyServiceHandler)
public | `bool` | RemoveService([IMyServiceBase](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyServiceBase)) | Remove a [IMyServiceBase](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyServiceBase) `object` from the [IMyServiceHandler](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyServiceHandler)
public | `T` | GetServiceAs<`T`>(string) | Get an [IMyServiceBase](https://github.com/ZhakalenDk/Oiski.School.ParkAndWash_H2_2021/wiki/IMyServiceBase) converted to an instance of type `T` and returns the first occurence that matches the `string` value, as an instance of type `T`
internal static | `CType` | ConvertGeneric<`Type`,`CType`>(`Type`) | Convert the `value` of a generic `Type` to `CType`. Returns the `value` of the converted element if the conversion was successful; otherwise the `default` `value` of the converted element