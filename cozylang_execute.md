```gml
function cozylang_execute(fn,args,cozyState)
```

*Returns:* Array\<Any\>

Runs a function `fn` with arguments `args` on the given `cozyState`. The return array is at most 1 index in length, it's first value is a boolean that denotes if execution was successful, and every value after the 0th index are the return values.

```js
var myFunction = env.compileFile("script.cozy");

var result = cozylang_execute(myFunction,[],state);
if (result[0])
{
	show_debug_message(result[1]);
}
```

This function does not wrap anything in a `try` block, implementation for this will be added.

If `fn` is a Function and not a [CozyFunction](CozyFunction), it will be ran and its return result will be the second value in the return array.

If `fn` cannot be ran, this function will return that it was unsuccessful and have a single return value of undefined.

# Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| `fn` | Function OR [Struct.CozyFunction](CozyFunction) | The function to run. |
| `args` | Array\<Any\> | The arguments to pass in. |
| `cozyState` | [Struct.CozyState](CozyState) | The state to run the function. |

# See also

- [CozyFunction](CozyFunction)
- [CozyState](CozyState)
- [is_cozyfunc](is_cozyfunc)
- [cozylang_try_execute](cozylang_try_execute)