## Default Types
Kepler has a few built in types:
- [Integer](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Default-Types#integer)
- [Unsigned Integer](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Default-Types#unsigned-integer)
- [Float](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Default-Types#float)
- [String](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Default-Types#string)
- [Boolean](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Default-Types#boolean)

### Integer
A signed 32 bit integer value. This type cannot have any decimal places.
###### Min value: `-2147483648`
###### Max value: `2147483647`
###### Default value: `0`
###### Kepler Name: `Int`

### Unsigned Integer
An unsigned 32 bit integer value. This type cannot have any decimal places, and cannot be negative.
###### Min value: `0`
###### Max value: `4294967295`
###### Default value: `0`
###### Kepler Name: `uInt`

### Float
A signed 64 bit floating point value. This type can have decimal places.
###### Default value: `0`
###### Kepler Name: `Float`

### String
A string of characters.
###### Default value: `""`
###### Kepler Name: `String`

### Boolean
A binary value, either `True` or `False`
###### Default value: `False`
###### Kepler Name: `Boolean`