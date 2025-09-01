```gml
function CozyLibrary(name,bytecode) constructor
```

*CozyLibrary* is a class for libraries in Cozy, they can be applied to a [CozyState](CozyState) by using [`applyLibrary`](CozyLibrary#applyLibrary). CozyLibraries can also be made using a [CozyLibraryBuilder](CozyLibraryBuilder) struct.

See [Libraries](Libraries) for more information on libraries in Cozy.

# Members

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of this library. |
| `func` | [Struct.CozyFunction](CozyFunction) OR Function | The function to be ran on a CozyState. |
| `children` | Struct | A struct of all sub-libraries in this library, with the key being the sub-libraries's names. |

# Methods

## `addChild`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the sub-library to add. |
| `library` | CozyLibrary | The sub-library to add. |

*Returns:* Undefined

Adds a sub-library to the library. If a library with the name already exists a warning will be put into GameMaker's output.

## `removeChild`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the sub-library to add. |

*Returns:* Undefined

Removes a sub-library from the library if it exists.

## `applyToState`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `state` | CozyState | The name of the sub-library to add. |
| `applyChildren` | Boolean | Whether or not to apply the library's sub-libraries. |

*Returns:* Undefined

Applies the sub-libraries onto `state` if `applyChildren` is true, and applies `func` onto the given `state`. If `func` is a Function and not a CozyFunction, `func` must take in the CozyState as it's only argument. Otherwise the `CozyFunction` will be ran normally.

# See also

- [CozyLibraryBuilder](CozyLibraryBuilder)
- [Libraries](Libraries)