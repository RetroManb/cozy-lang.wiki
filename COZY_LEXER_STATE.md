```gml
enum COZY_LEXER_STATE
```

*COZY_LEXER_STATE* is an enum used by the [CozyLexer](CozyLexer) to keep track of the lexer's state.

| Name | Value | Description |
| ---- | ----- | ----------- |
| `DEFAULT` | `0` | The default state. |
| `STRING_LITERAL` | `1` | In a string. |
| `NUMBER_LITERAL` | `2` | In a number. |
| `IDENTIFIER` | `3` | In an identifier or keyword. |
| `OPERATOR` | `4` | In an operator. |
| `COMMENT` | `5` | In a comment. `/// ...` |
| `COMMENT_BLOCK` | `6` | In a comment block. `/* */` |
| `DIRECTIVE` | `7` | In a directive. `#...` |
| `__SIZE__` | `8` | The amount of lexer states. |

# See also

- [CozyLexer](CozyLexer)