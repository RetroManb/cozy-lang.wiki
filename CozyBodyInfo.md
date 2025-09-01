```gml
function CozyBodyInfo() constructor
```

*CozyBodyInfo* is a class used internally for compilation to determine the current state of a body.

# Members

| Name | Type | Description |
| ---- | ---- | ----------- |
| `pushStackOnReturn` | Boolean | Whether or not a return statement should compile to push onto the stack or to actually return execution. |

# Methods

## `inheritFrom`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `bodyInfo` | Struct.CozyBodyInfo | The other CozyBodyInfo to inherit from. |

*Returns:* Undefined

Inherit members from another CozyBodyInfo.