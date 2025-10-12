```gml
function CozyEnvironmentFlags() constructor
```

*CozyEnvironmentFlags* is a class made to hold [environment flags](Environment#Environment-flags) for a [CozyEnvironment](CozyEnvironment).

See [Environment flags](Environment#Environment-flags) for more information.

# Members

| Name | Type | Description |
| ---- | ---- | ----------- |
| `operatorOverloading` | Boolean | Allow operator overloading? |
| `structLiteralsAreCozyObjects` | Boolean | Make CozyObjects instead of structs when creating a struct literal? |
| `alwaysCallParentConstructor` | Boolean | Always call the parent constructors on classes? |
| `structGetterSetters` | Boolean | Use [COZY_NAME_GET](COZY_NAME_GET) and [COZY_NAME_SET](COZY_NAME_SET) methods on structs when getting/setting a variable from a struct? |
| `canDeleteAnyStruct` | Boolean | Don't use [COZY_NAME_CANDELETE](COZY_NAME_CANDELETE) struct methods to determine if it can be deleted by Cozy? |
| `importSubLibraries` | Boolean | Import a libraries sub-libraries on import? |
| `structsBypassRawAccess` | Boolean | Do structs bypass rawget and rawset methods? |
| `arrayMultiplication` | Boolean | Allow multiplicative operations on arrays? |

# See also

- [CozyEnvironment](CozyEnvironment)
- [Environment](Environment)
- [Environment flags](Environment#Environment-flags)