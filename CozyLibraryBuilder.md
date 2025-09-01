```gml
function CozyLibraryBuilder(name) constructor
```

*CozyLibraryBuilder* is a class made to streamline the process for creating a [CozyLibrary](CozyLibrary) struct. All methods except for [`build`](CozyLibraryBuilder#build) returns the same CozyLibraryBuilder struct so that you can chain together function calls.

See [Libraries](Libraries) for more information on libraries in Cozy.

# Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the library. |

# Methods

## `setGlobal`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the global variable to set. |
| `value` | Any | The value of the global variable to give. |

*Returns:* Struct.CozyLibraryBuilder

Sets a global variable `name` to `value` for the library.

## `setConst`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the global variable to set. |
| `value` | Any | The value of the global variable to give. |

*Returns:* Struct.CozyLibraryBuilder

Sets a constant variable `name` to `value` for the library. Setting an already existing dynamic constant will throw an error.

## `setDynamicConst`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the global variable to set. |
| `value` | Function OR [Struct.CozyFunction](CozyFunction) | The value of the global variable to give. |

*Returns:* Struct.CozyLibraryBuilder

Sets a dynamic constant variable `name` to `value` for the library. Setting an already existing regular constant will throw an error.

## `addLibrary`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the library to set. |

*Returns:* Struct.CozyLibraryBuilder

Adds a new [CozyObject](CozyObject) to be added as a global variable.

## `inLibraryScope`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the library to target. |

*Returns:* Struct.CozyLibraryBuilder

Causes the CozyLibraryBuilder to target a specific CozyObject that was added with [`addLibrary`](CozyLibraryBuilder#addLibrary).

## `inGlobalScope`

*Returns:* Struct.CozyLibraryBuilder

Causes the CozyLibraryBuilder to target nothing.

## `build`

*Returns:* Struct.CozyLibrary

Builds the a new CozyLibrary from the settings provided in the CozyLibraryBuilder.

# See also

- [CozyLibrary](CozyLibrary)
- [Libraries](Libraries)