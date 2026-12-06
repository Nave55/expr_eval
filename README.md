Library that can parse a string representing a math expression and evaluates it to a f64.

### Example
```odin
if val, ok := eval("(4 << 1) * 30"); ok {
	fmt.println(val)
}

>> 240
```

To print an error if there is one add a true argument
```odin 
eval("1 * 20 !", true)

>> Unexpected token '!':
   '20 * 30 !'
            ^
``` 

```odin 
eval("* 1 20", true)

>> Unexpected token in prefix position '*':
   '* 1 20'
    ^
``` 

### Valid Tokens
```odin
TokenType :: enum u8 {
	ADD,               // '+'
	SUBTRACT,          // '-'
	DIVIDE,            // '/'
	MULTIPLY,          // '*'
	POWER,             // '**'
	TRUNCATED_MODULO,  // '%'
	FLOORED_MODULO,    // '%%'
	LEFT_PAREN,        // '('
	RIGHT_PAREN,       // ')'
	DOT,               // '.'
	AND,               // '&'
	OR,                // '|'
	XOR,               // '~'
	SHIFT_LEFT,        // '<<'
	SHIFT_RIGHT,       // '>>'
	WHOLE_NUMBER,      // '42'
	FRACTIONAL_NUMBER, // '4.0', '4.4', '2.2'
	ERROR,
	END,
}
```
