<picture>
  <img
    align="right"
    width="25%"
    height="25%"
    alt="Cozy Logo"
    src="https://github.com/RetroManb/cozy-lang/blob/main/logo.png">
</picture>

> *This wiki is unfinished*

*Cozy* is a programming language that's like the weird hybrid of majorly [Catspeak](https://github.com/katsaii/catspeak-lang) (by [@katsaii](https://github.com/katsaii)), Lua, C#, Java, Javascript, and other languages. Cozy is for use in GameMaker projects to embed scripts into a game.

Thank you to @katsaii for creating Catspeak as it *heavily* inspired this language's features and how it works internally.

# Documentation

- [GML Documentation](GML-Documentation) - Read this for documentation on the GameMaker side.
- [Cozy Documentation](Cozy-Documentation) - Read this for documentation on the Cozy side.

# Performance

Performance for Cozy has yet to be directly tested.

# Examples

## Fizzbuzz
```java
/// FizzBuzz
/// Also yes comments are triple-slashes, not double, sorry.
import cozy.std;
import cozy.string;

local count = 100;

for (local i = 1; i <= count; i += 1) {
	local out = "";
	
	if (i % 3 == 0) {
		out += "Fizz";
	}
	if (i % 5 == 0) {
		out += "Buzz";
	}
	if (out == "") { // OR string.IsEmpty(out)
		out = string.ToString(i);
	}
	
	print(out);
}
```

## Standard output / error
```java
import cozy.std;

print("Hello, Print!");
	/// Prints Hello, Print!

stdout.WriteLine("Hello, WriteLine!");
	/// Prints Hello, WriteLine!

stdout.Write("Hello, Write!");
	/// Doesn't print anything
stdout.Flush();
	/// Prints Hello, Write!

stderr.WriteLine("Hello, stderr!");
	/// Doesn't error, but prints Hello, stderr! to standard error
```