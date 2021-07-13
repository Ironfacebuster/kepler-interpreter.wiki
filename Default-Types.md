Type assignment is done automatically based on context, but can be done manually as well.

For example: `int_1 is 1` will set `int_1`'s type to `Int`, and value to `1`.

However, `int_1 is Int` will set `int_1`'s type to `Int`, but assign a default value of `0`.

The following is a list of the current types:
- [Integer](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Default-Types#integer)
- [Unsigned Integer](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Default-Types#unsigned-integer)
- [Float](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Default-Types#float)
- [String](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Default-Types#string)
- [Boolean](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Default-Types#boolean)
- [NaN](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Default-Types#nan)

### Integer
A signed 32 bit integer value. This type cannot have any decimal places.
###### Min value: `-2147483648`
###### Max value: `2147483647`
###### Default value: `0`
###### Kepler Name: `Int`

### Unsigned Integer
An unsigned 32 bit integer value. This type cannot have any decimal places, and cannot be negative.
###### Min value: `u0`
###### Max value: `u4294967295`
###### Default value: `u0`
###### Kepler Name: `uInt`

### Float
A double precision 64 bit number. Really more of a "double" than a "float". This type can have decimal places.
###### Default value: `0.0`
###### Kepler Name: `Float`

### String
A string of characters.
###### Default value: `""`
###### Kepler Name: `String`

### Boolean
A binary value, either `True` or `False`
###### Default value: `False`
###### Kepler Name: `Boolean`

### NaN
A type that represents something that isn't a number.
###### Kepler Name: `NaN`