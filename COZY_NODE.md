```gml
enum COZY_NODE
```

*COZY_NODE* is an enum that defines the types of [CozyNodes](CozyNode) in Cozy.

| Name | Value | Description |
| ---- | ----- | ----------- |
| `LITERAL` | `0` | A literal. |
| `BIN_OPERATOR` | `1` | A binary/infix operator. |
| `PRE_OPERATOR` | `2` | A prefix operator |
| `POST_OPERATOR` | `3` | A postfix operator. |
| `BODY` | `4` | A body of statements. |
| `ROOT` | `5` | The root. |
| `IDENTIFIER` | `6` | An identifier. |
| `LOCAL_VARIABLE` | `7` | A local variable declaration. |
| `IF` | `8` | An if statement. |
| `WHILE` | `9` | A while loop |
| `FOR` | `10` | A for loop. |
| `DO_WHILE` | `11` | A do-while loop. |
| `RETURN` | `12` | A return statement. |
| `CONTINUE` | `13` | A continue statement. |
| `BREAK` | `14` | A break statement. |
| `SWITCH` | `15` | A switch statement. |
| `CASE` | `16` | A switch case. |
| `CASE_DEFAULT` | `17` | A default switch case. |
| `ARRAY_LITERAL` | `18` | An array literal. |
| `STRUCT_LITERAL` | `19` | A struct literal. |
| `FUNC_DECLARATION` | `20` | A func statement. |
| `FUNC_EXPRESSION` | `21` | A func expression. |
| `LOCAL_FUNC` | `22` | A local func statement. |
| `IMPORTS` | `23` | A node of IMPORT nodes. |
| `IMPORT` | `24` | A library import. |
| `CALL` | `25` | A function call. |
| `FUNC_ARGS` | `26` | A functions arguments. |
| `ARGUMENT` | `27` | A function argument. |
| `ARGUMENT_PARAMS` | `28` | A function `params` argument. |
| `DIRECTIVES` | `29` | A node of DIRECTIVE nodes. |
| `DIRECTIVE` | `30` | A directive. |
| `CLASS_STRICT` | `31` | A classes strict node. |
| `CONST_VARIABLE` | `32` | A constant variable declaration. |
| `CONST_FUNC` | `33` | A constant function statement. |
| `LOCAL_CONST_VARIABLE` | `34` | A local constant variable declaration. |
| `LOCAL_CONST_FUNC` | `35` | A local constant function expression. |
| `CLASS` | `36` | A class declaration. |
| `CLASS_CONSTRUCTOR` | `37` | A classes constructor. |
| `CLASS_DESTRUCTOR` | `38` | A classes destructor. |
| `CLASS_PROPERTY` | `39` | A classes property. |
| `CLASS_FUNC` | `40` | A classes function. |
| `TOKEN` | `41` | A [token](CozyToken). |
| `LOCAL_CLASS` | `42` | A local class statement. |
| `CONST_CLASS` | `43` | A constant class statement. |
| `CLASS_PROPERTY_GETTER` | `44` | A class property getter. |
| `CLASS_PROPERTY_SETTER` | `45` | A class property setter |
| `NEW_OBJECT` | `46` | A new statement. |
| `LOCAL_CONST_CLASS` | `47` | A local constant class statement. |
| `MODIFIERS` | `48` | A list of MODIFIER nodes. |
| `MODIFIER` | `49` | A modifier. |
| `CLASS_OPERATOR` | `50` | A classes operator. |
| `IMPORTONLY` | `51` | A library import that ignores sub-libraries. |
| `IF_EXPRESSION` | `52` | An if expression. |
| `__SIZE__` | `53` | The amount of node types. |

# See also

- [CozyNode](CozyToken)
- [CozyParser](CozyParser)
- [CozyCompiler](CozyCompiler)