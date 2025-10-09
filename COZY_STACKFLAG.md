```gml
enum COZY_STACKFLAG
```

*COZY_STACKFLAG* is an enum that defines the types of [stack flags](CozyStackFlag) in Cozy.

| Name | Value | Description |
| ---- | ----- | ----------- |
| `NONE` | `0` | No type, never used. |
| `ARG_END` | `1` | Marks the end of function call arguments. |
| `ARRAY_END` | `2` | Marks the end of an array literal. |
| `STRUCT_END` | `3` | Marks the end of a struct literal. |
| `__SIZE__`| `4` | The amount of stack flags. |

# See also

- [CozyCompiler](CozyCompiler)
- [CozyStackFlag](CozyStackFlag)
- [CozyState](CozyState)