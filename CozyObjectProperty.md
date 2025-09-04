```gml
function CozyObjectProperty(name,object,getter,setter,initializer,modifiers) constructor
```

*CozyObjectProperty* is a class that defines an object property for a [CozyObject](CozyObject), it has a getter, setter, and initializer.

A value can be checked if it is a CozyObjectProperty by using [is_cozyproperty](is_cozyproperty).

See [Properties](Classes#Properties) for more information.

# Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the property. |
| `object` | Struct.CozyObject | The CozyObject that owns this property. |
| `getter` | Function OR [Struct.CozyFunction](CozyFunction) OR Undefined | The getter for this property. |
| `setter` | Function OR Struct.CozyFunction OR Undefined | The setter for this property. |
| `initializer` | Function OR Struct.CozyFunction OR Undefined | The initializer for this property. Defaults to undefined. |
| `modifiers` | Array\<String\> | The modifiers this property has. |

# Members

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the property. |
| `object` | Struct.CozyObject | The CozyObject that owns this property. |
| `getter` | Function OR Struct.CozyFunction OR Undefined | The getter for this property. |
| `setter` | Function OR Struct.CozyFunction OR Undefined | The setter for this property. |
| `initializer` | Function OR Struct.CozyFunction OR Undefined | The initializer for this property. |
| `modifiers` | Array\<String\> | The modifiers this property has. |

# Methods

## `hasModifiers`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the modifier to check. |

*Returns:* Boolean

Checks if this property has the given modifier `name`.

## `get`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `args` | Array\<String\> | The name of the modifier to check. |
| `state` | [Struct.CozyState](CozyState) | The execute the getter. |

*Returns:* Any

Calls the getter with the arguments `args` and returns its return value.

Throws an error if there is no getter or if there was nothing returned.

## `set`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `args` | Array\<String\> | The name of the modifier to check. |
| `state` | Struct.CozyState | The execute the getter. |

*Returns:* Any

Calls the setter with the arguments `args`.

Throws an error if there is no setter.

## `toString`

*Returns:* String

Returns this property as a string.

# See also

- [CozyClass](CozyClass)
- [CozyObject](CozyObject)
- [Properties](Classes#Properties)
- [is_cozyproperty](is_cozyproperty)