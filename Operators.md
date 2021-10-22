Depending on the context, operators may do different things.

Assignment Operators:
- [is](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Operators#assignment-is)
- [and](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Operators#assignment-and)

Math Operators:
- [+ (add)](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Operators#math-add)
- [- (subtract)](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Operators#math-subtract)
- [* (multiply)](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Operators#math-multiply)
- [/ (divide)](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Operators#math-divide)
- [% (modulus)](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Operators#math-modulus)

Equality Operators:
- [equals](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Operators#equality-equals)
- [== (strict equality)](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Operators#equality-strict)
- [> (greater than)](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Operators#equality-greater-than)
- [< (less than)](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Operators#equality-less-than)
- [>= (greater than or equal to)](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Operators#equality-greater-than-or-equal)
- [<= (less than or equal to)](https://github.com/Ironfacebuster/kepler-interpreter/wiki/Operators#equality-less-than-or-equal)

### Assignment IS
Can be used to assign a value to a variable, as well as to initialize a variable.
> Example Usage: `var_name is 5`

> Expected Output: **variable with value equal to integer 5.**

### Assignment AND
Can be used to continue assignment to a single variable.
> Example Usage: `bool_ex is Boolean and is True`

> Expected Output: **variable with assigned Boolean type, and value equal to True.**

### Math ADD
Can be used to add two numbers together, or alternatively to concatenate strings together.
> Example Usage: `print 1 + 1`

> Expected Output: `2`

### Math SUBTRACT
Subtracts the right side value from the left.
> Example Usage: `print 5 - 1`

> Expected Output: `4`

### Math MULTIPLY
Multiplies the value to the left of the operator by the right.
> Example Usage: `print 10 * 10`

> Expected Output: `100`

### Math DIVIDE
Divides the value to the left of the operator by the right.
> Example Usage: `print 6 / 2`

> Expected Output: `3`

### Math MODULUS
Divides the value on the left by the value on the right, and returns the remainder.
> Example Usage: `print 6 % 2`

> Expected Output: `0`

### Equality EQUALS
Directly compares the left side to the right side. 


> Example Usage: `print 5.0 equals 5`

> Expected Output: `True`

### Equality STRICT
Similar to EQUALS, but with a type check.

`If compared types are not the same, output will be False.`

> Example Usage: `print 5.0 == 5`

> Expected Output: `False`

### Equality GREATER THAN
Checks if the left side is greater than the right side.
> Example Usage: `print 100 > 99`

> Expected Output: `True`

### Equality LESS THAN
Checks if the left side is less than the right side.
> Example Usage: `print 5 < 4`

> Expected Output: `False`

### Equality GREATER THAN OR EQUAL
Checks if the left side is greater or equal to the right side.
> Example Usage: `print 100 >= 99`

> Expected Output: `True`

### Equality LESS THAN OR EQUAL
Checks if the left side is less than or equal to the right side.
> Example Usage: `print 5 <= 4`

> Expected Output: `False`