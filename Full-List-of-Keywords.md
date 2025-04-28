# Full list of keywords
| Keyword |      Use       |
| ------- | -------------- |
| `set`   | Variable declaration indicator |
| `label`   | Label declaration indicator |
| `class` | Class declaration indicator |
| `sub` | Subroutine declaration indicator |
| `subend` | Subroutine end indicator |
| `classend` | Class end indicator |
| `return` | Return statement |
| `throw ` | Exception throw statement |
| `port`   | Package import |
| `inst`   | Class instantiator |
| `to`   | Variable readability indicator |
| `from`   | Package indexer |
| `of`   | Array indexer |
| `with`   | Class inheritance |
| `comp`   | Conditional statement |
| `jump` | Program counter jump |
| `print` | Console output |
| `statically` | Variable declaration modifier |
| `finally` | Variable declaration modifier |
| `globally` | Declaration modifier

| Operators |  Use |
| ----- | -----|
| Conditional Operations | ------ |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |
| `==` | Equal to |
| `&&` | And |
| `\|\|` | Or |
| `!` | Not |
| Numerical Operations | ------ |
| `+` | Addition |
| `-` | Subtraction (Negative) |
| `*` | Multiplication |
| `/` | Division |
| `-*` | Complete Subtraction |
| Lexical Operations | ------ |
| `()` | Expression Groupings |
| `[]` | Conditional Groupings |
| `{}` | Array Groupings |
| `;` | Statement end indicator |

| Data Type | Description |
| ---- | ---- |
| StringValue | Text or a collection of characters |
| NumberValue | Numerical literals |
| FloatValue | Floating point literals |
| BooleanValue | True or false value |
| VoidValue | Empty value |
| MethodValue | Value containing data about a method |
| SubroutineValue | Value containing data about a subroutine |
| ReturnValue | A wrapper used to mark data as being returned. |
| AttributeValue | A subtype of a MethodValue which has a pre-defined immutable function when referenced. (Ex. `length` when referring to arrays)
| ProgramCounter | Background value used for counting the program steps |
| Environment | Stores scope information |
| Value | Placeholder parent class |