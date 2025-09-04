```gml
enum COZY_TOKEN
```

*COZY_TOKEN* is an enum that defines the types of [CozyTokens](CozyToken) in Cozy.

| Name | Value | Description |
| ---- | ----- | ----------- |
| `EOF` | `0` | End of file. |
| `LEFT_BRACKET` | `1` | A left bracket character. `{` |
| `LEFT_PAREN` | `2` | A left parenthesis character. `(` |
| `LEFT_SQ_BRACK` | `3` | A left square bracket character. `[` |
| `RIGHT_BRACKET` | `4` | A right bracket character. `}` |
| `RIGHT_PAREN` | `5` | A right parenthesis character. `)` |
| `RIGHT_SQ_BRACK` | `6` | A right square bracket character. `]` |
| `IDENTIFIER` | `7` | An identifier. |
| `LITERAL` | `8` | A literal value. |
| `OPERATOR` | `9` | The `operator` keyword. |
| `SEMICOLON` | `10` | A semicolon character. `;` |
| `COLON` | `11` | A colon character. `:` |
| `COMMA` | `12` | A comma character. `,` |
| `PARAMS` | `13` | The `params` keyword. |
| `IF` | `14` | The `if` keyword. |
| `ELSE` | `15` | The `else` keyword. |
| `WHILE` | `16` | The `while` keyword. |
| `FOR` | `17` | The `for` keyword. |
| `FUNC` | `18` | The `func` keyword. |
| `SWITCH` | `19` | The `switch` keyword. |
| `CASE` | `20` | The `case` keyword. |
| `DEFAULT` | `21` | The `default` keyword. |
| `RETURN` | `22` | The `return` keyword. |
| `BREAK` | `23` | The `break` keyword. |
| `CONTINUE` | `24` | The `continue` keyword. |
| `IMPORT` | `25` | The `import` keyword. |
| `LOCAL` | `26` | The `local` keyword. |
| `CONST` | `27` | The `const` keyword. |
| `GOTO` | `28` | The `goto` keyword. |
| `DO` | `29` | The `do` keyword. |
| `CLASS` | `30` | The `class` keyword. |
| `PROPERTY` | `31` | The `property` keyword. |
| `CONSTRUCTOR` | `32` | The `constructor` keyword. |
| `DESTRUCTOR` | `33` | The `destructor` keyword. |
| `NEW` | `34` | The `new` keyword. |
| `BACKSLASH` | `35` | A backslash character. `\` |
| `LAMBDA_OPERATOR` | `36` | The characters `=>`. |
| `HASHTAG` | `37` | A hashtag character. `#` |
| `AT` | `38` | An at symbol character. `@` |
| `DIRECTIVE` | `39` | A directive. |
| `EOL` | `40` | End of line. |
| `OPERATOR_KW` | `41` | The `operator` keyword. |
| `MODIFIER` | `42` | A modifier keyword. |
| `COMMENT` | `43` | A comment. |
| `__SIZE__` | `44` | The amount of tokens. |

# See also

- [CozyToken](CozyToken)
- [CozyLexer](CozyLexer)
- [CozyParser](CozyParser)