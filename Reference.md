This section contains the reference documentation for the XmlDsl tool.

## Notes

In format, using RegExp like syntax to express the syntax of the language.

## Variable Types

XmlDsl contains 12 types

- **Number**: A number is a numeric value. It can be an integer or a floating point number.
  Examples: `1`, `1.0`, `-1`, `-1.0`, `0xabc`, `0o765`, `0b101`, `10_000_000`
- **String**: A string is a sequence of characters enclosed in single or double quotes.
  Examples: `'hello'`, `"world"`
- **Boolean**: A boolean is a value that is either `true` or `false`.
  Examples: `true`, `false`
- **List**: A list is an ordered collection of values. The values can be of any type.
  Examples: `[1, 'a', true, [1]]`
- **Empty**: The empty type represents an empty value.
  Examples: `empty`
- **Null**: The null type represents a null value.
  Examples: `null`
- **Element**: An element is a node in an XML document.
- **Function**: A function is a block of code that can be executed.
- **Type**: A type is a category of values.
  Example: `number`, `string`, `boolean`, `list`
- **Set**: A set is an unordered collection of unique values.
  Example: `<1, true, 'a'>`
- **Dict**: A dict is a collection of key-value pairs.
  Example: `{"a": 1, 2: true}`
- **Pair**: A pair is a key-value pair.
  Example: `pairOf(1, true)`

## Naming

Names can contain letters, numbers, and underscores.
Names must start with a letter or an underscore.
Names can contain special characters if enclosed in backticks(`).

Format:
```regexp
[a-zA-Z_][a-zA-Z0-9_]*
`[a-zA-Z_][a-zA-Z0-9_\-.:]*`
```

## Variable Declarations

Variables can be declared using the `val`, `var` and `attr` keyword.  
The `val` keyword is used to declare a read-only variable.
The value of a `val` variable cannot be changed once it is assigned.  
The `var` keyword is used to declare a mutable variable.
The value of a `var` variable can be changed after it is assigned.  
The `attr` keyword is used to declare an attribute.
The value of a `attr` variable is similar to a `var` variable,
but it is used to represent an attribute.  

Format:
```regexp
(val|var|attr)\s+<< name >>\s*(=\s*<< expression >>)?(\s*,\s*<< name >>\s*(=\s*<< expression >>)?)*
```

Example:
```
val a = 1
var b = a + 2
attr c = "hello"
```

## Variable Assignment

Variables can be assigned using the `=` operator.  
Format:
```regexp
<< name >>\s*=\s*<< expression >>
```

Example:
```
b = 10
```

## Function Declarations

Functions can be declared using the `fun` keyword.
A function can have zero or more parameters and zero or one return values.

Format:
```regexp
fun\s*<< name >>\s*\(\s*<< parameters >>\s*\)\s*\{<< body >>}
```

Parameters Format:
```regexp
<< name >>\s*(,\s*<< name >>\s*)*,?
```

Example:
```
fun add(a, b) {
    return a + b
}
```

## Function Calls

Format:
```regexp
<< name >>\(<< arguments >>\)
```

Arguments Format:
```regexp
<< expression >>\s*(,\s*<< expression >>\s)*
```

Example:
```
add(1, 2)
```

## Element Declarations

Format:
```regexp
<< name >>\s*\{ << body >> }
```

Example:
```
ele {
    attr a = 1
}
`spec:ele` {
    attr a = 1
}
```

## Equality & Comparison

The `==` operator is used to check if two values are equal,
and the `!=` operator is used to check if two values are not equal.

Format:
```regexp
<< expression >>\s*[!=]=\s*<< expression >>
```

Example:
```
a == 1
b != "str"
```

The `<`, `>`, `<=`, and `>=` operators are used to compare two numbers.

Format:
```regexp
<< expression >>\s*[><]=?\s*<< expression >>
```

Example:
```
1 > 2
2 <= 5
a < 0
b >= a
```

## Logical Operators

The `&&`, `||`, and `!` operators are used to perform logical operations, such as AND, OR, and NOT.

Format:
```regexp
<< expression >>\s*[&|]{2}\s*<< expression >>
!<< expression >>
```

Example:
```
a && b
c || d
!e
```

The `in`, and `!in` operators are used to check if a value is present in a list, set or dict,
or to check if a string contains a substring.

Format:
```regexp
<< expression >>\s*!?in\s*<< expression >>
```

Example:
```
a in <"a", 0, true>
"a" in "asd"
0 !in [1, 2, 3]
```

## Arithmetic Operators

The `+`, `-`, `*`, `/`, and `%` operators are used to perform arithmetic operations,
such as addition, subtraction, multiplication, division, and modulus.

Format:
```regexp
<< expression >>\s*[+\-*/%]\s*<< expression >>
```

Example:
```
1 + 1
2 - 1
3 * 2
4 / 2
5 % 2
```

The `+=`, `-=`, `*=`, `/=`, and `%=` operators are used to perform arithmetic operations and assign the result to a variable.

Format:
```regexp
<< name >>\s*[+\-*/%]=\s*<< expression >>
```

Example:
```
a += 1
b -= 5
c *= 3
```

## String Concatenation

The `+` operator is used to concatenate two strings.

Format:
```regexp
<< string >>\+<< expression >>
```

Example:
```
"Hello, " + "world!"
"Hello, " + a
```

## String Interpolation

String interpolation is a way to embed expressions within a string literal.

Format:
```regexp
\$<< name >>
\$\{<< expression >>}
```

Examples:
```
"Hello, $name!"
"Hello, ${1 + 2}!"
```

## List Operations

The `[]` operator is used to access elements in a list.

Format:
```regexp
<< list >>\[<< expression >>]
```

Example:
```
[1, 2, 3][0]
a[2]
```

The `+` operator is used to concatenate a value or a list to another list.

Format:
```regexp
<< list >>\s*\+\s* << expression >>
```

Example:
```
[1, 2] + 3
[1, 2] + [3, 4]
```

The `-` operator is used to remove an element(s) from a list.

Format:
```regexp
<< list >>\s*-\s*<< expression >>
```

Example:
```
[1, 2, 3] - 2
[1, 2, 3] - [2, 3]
```

## Set Operations

Set is unordered collection of unique values, so it does not support indexing.
The operations of list can be applied to set without indexing.

Example:
```
<1, 2, 3> + 4
<1, 2, 3> - 2
<1, 2, 3> + <4, 5>
<1, 2, 3> - <2, 3>
```

## Dict Operations

The `[]` operator is used to access values in a dict.

Format:
```regexp
<< dict >>\[<< expression >>]
```

Example:
```
{'a': 0, 'b': 5}['a']
```

The `+` operator is used to add a key-value pair or another dict to a dict.

Format:
```regexp
<< dict >>\s*\+\s*<< pair >>
<< dict >>\s*+\s*<< dict >>
```

Example:
```
{"a": 1} + pairOf("b", 2)
{"a": 1} + {"b": 2}
```

The `-` operator is used to remove a key-value pair(s) from a dict.

Format:
```regexp
<< dict >>\s*-\s*<< key >>
```

Example:
```
{"a": 1, "b": 2} - "a"
```

## Range Operations

The `..` operator is used to create a range of numbers.

Format:
```regexp
<< start-inclusive >>\s*..\s*<< end-exclusive >>
```

Example:
```
0..5
1..a
```

## Conditional Statements

The `if` and `else` keywords are used to create conditional statements.

Format:
```regexp
if\s*<< condition >>\s*\{ << body >> }\s*else\s*\{ << body >> }
```

Example:
```
if a == 0 {
    panic("Error!")
}
else {
    print("Success!")
}
```

## Loop Statements

The `for` keyword is used to create loop statements.

Format:
```regexp
for\s*<< variable >>\s*in\s*<< expression >>\s*\{ << body >> }
```

Example:
```
for i in [1, 2, 3] {
    print(i)
}
for p in {"a": 1, "b": 2, "c": 3} {
    print("${p[0]}: ${p[1]}")
}
```

The `while` keyword is used to create a loop that continues as long as a condition is true.

Format:
```regexp
while\s*<< condition >>\s*\{ << body >> }
```

Example:
```
while a < 10 {
    a += 1
}
```

## Import / Export

The `import` keyword can import variables from other file.

Format:
```regexp
import\s*"<< file >>"
```

Example:
```
import "export.xd"
```

The `export` keyword can export the variable to other file.

Format:
```regexp
export << variable-decl >>
export << function-decl >>
```

**Note:** `export` only can be use on root scope

```
ele {
    export val something = "something" // unavailable
}
export val something = "something" // acceptable
```

## Comments

Comments can be added using the `//` characters, or by enclosing text in `/*` and `*/`.

Example:
```
// This is a comment
/* This is a
   multi-line comment */
```

## Built-in Fields

XmlDsl provides built-in fields for common operations.

- `VERSION`: The version of the XmlDsl tool.
- `JAVA_VERSION`: The version of the Java runtime.
- `OS`: The name of the operating system.
- `ARCH`: The architecture of the operating system.
- `FILE_SEPARATOR`: The file separator of the operating system.
- `PATH_SEPARATOR`: The path separator of the operating system.
- `LINE_SEPARATOR`: The line separator of the operating system.
- `USER_NAME`: The name of the user.
- `USER_HOME`: The home directory of the user.
- `DIR`: The current working directory.
- `PI`: The value of pi.

## Built-in Functions

XmlDsl provides built-in functions for common operations.

- `print`: Prints a value to the console. `print("Hello, world!")`
- `panic`: Throws message to the console and exits the program. `panic("Error!")`
- `pairOf`: Creates a pair of key-value. `pairOf("a", 1)`
- `pairs`: Returns the pairs of a dict. `pairs({"a": 1, "b": 2})`
- `keys`: Returns the keys of a dict. `keys({"a": 1, "b": 2})`
- `values`: Returns the values of a dict. `values({"a": 1, "b": 2})`
- `len`: Returns the length of a list or a string. `len([1, 2, 3])`
- `indexOf`: Returns the index of a value in a list. `indexOf([1, 2, 3], 2)`
- `join`: Joins the elements of a list with a separator. `join([1, 2, 3], ", ")`
- `split`: Splits a string into a list of substrings. `split("1,2,3", ",")`
- `replace`: Replaces a substring in a string. `replace("hello, world", "world", "there")`
- `trim`: Removes leading and trailing whitespace from a string. `trim("  hello  ")`
- `lower`: Converts a string to lowercase. `lower("HELLO")`
- `upper`: Converts a string to uppercase. `upper("hello")`
- `typeOf`: Returns the type of value. `typeOf(1)`
- `toInt`: Converts a string, number or boolean to an integer. `toInt(5.235)`
- `toString`: Converts a value to a string. `toString(1)`
- `format`: Formats a string, using java formater, see [examples](https://www.geeksforgeeks.org/java-string-format-method-with-examples/). `format("Hello, %s!", "world")`
- `toList`: Converts a value to a list. `toList(1)`
- `toSet`: Converts a value to a set. `toSet([1, 2, 3])`
- `floor`: Returns the largest integer less than or equal to a number. `floor(5.235)`
- `ceil`: Returns the smallest integer greater than or equal to a number. `ceil(5.235)`
- `round`: Returns the nearest integer to a number. `round(5.235)`
- `abs`: Returns the absolute value of a number. `abs(-5.235)`
- `sqrt`: Returns the square root of a number. `sqrt(25)`
- `pow`: Returns the value of a number raised to the power of another number. `pow(2, 3)`
- `toRad`: Converts an angle from degrees to radians. `toRad(90)`
- `toDeg`: Converts an angle from radians to degrees. `toDeg(1.5708)`
- `sin`: Returns the sine of an angle. `sin(1.5708)`
- `cos`: Returns the cosine of an angle. `cos(0)`
- `tan`: Returns the tangent of an angle. `tan(0)`
- `asin`: Returns the arc-sine of a number. `asin(1)`
- `acos`: Returns the arc-cosine of a number. `acos(0)`
- `atan`: Returns the arc-tangent of a number. `atan(0)`
- `log`: Returns the logarithm of a number. `log(10, 100)`
- `log10`: Returns the base 10 logarithm of a number. `log10(100)`
- `exp`: Returns the exponential value of a number. `exp(1)`
- `random`: Returns a random number between 0 and 1. `random()`
- `randomRange`: Returns a random number within a range. `randomRange(1, 10)`
