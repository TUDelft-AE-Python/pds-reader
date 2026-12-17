```{role} python(code)
:language: python
```

(ch:assignment)=
# Variable assignment, expressions and types
In this chapter we describe the building blocks which you need to write a program. First we have a look at variables, which represent the way in which a computer stores data. But there are different types of data: numbers or bits of text for instance. There are also different kinds of numbers, and of course there are more data types than just text and numbers, like switches (called "booleans"or "logicals") and tables ("lists"). The type of variable is defined by the assignment statement; the programming line giving the variable its name, type and value. Therefore we first concentrate the assignment statement and then the different data types are discussed.

In this reader we'll often use examples to introduce and explain programming concepts. The example we'll start out with in this chapter is a program to solve a second order polynomial equation. We will use this example to discuss the use of variables in systematic fashion.


``` {code-block} python
:caption: ABC solver

import math

print("To solve ax2 + bx + c = 0   :")

a = float(input("Enter the value of a: "))
b = float(input("Enter the value of b: "))
c = float(input("Enter the value of c: "))

D = b ** 2 - 4.0 * a * c

x1 = (-b - math.sqrt(D)) / (2.0 * a)
x2 = (-b + math.sqrt(D)) / (2.0 * a)

print("x1 =", x1)
print("x2 =", x2)
```


Before we start some notes about this program. Copy the above code snippet to your editor and run it and you will see the effect.

- note how {python}`**` is used to indicate the power function. So {python}`5 ** 2` will yield 25, and {python}`16 ** 0.5` will yield 4.
- the program uses a function called {python}`sqrt()`; the square root function. This function is not a standard Python function. It is part of the math module, supplied with Python. When you need functionality of such external modules in your code, you can use the {python}`import` statement at the beginning of your code to make these modules accessible. The expression {python}`math.sqrt()` tells Python that the sqrt() function should be obtained from the imported math module. You'll learn more about using modules in chapter  {ref}`ch:modules`.
- After you have run the program, you can type `D` in the shell to see the value of the discriminant. All variables can be checked this way.
- Note the difference between text input and output. There is no resulting value returned by the {python}`print`function, while the {python}`input`function does return a value, which is then stored in a variable. The argument of the input-function calls is between the brackets: it's a prompt text, which will be shown to the user before he enters his input.

## Basic scalar types
### Float: variable type for floating point values
Floating point variables, commonly referred to as floats, are used for real numbers with decimals. These are the numbers as you know them from your calculator. Operations are similar to what you use on a calculator. For power you should use the asterisk twice, so $x^y$ would be {python}`x ** y`.

They are stored in a binary exponential way with base 2 (binary). This means that values which are round values in a decimal systems sometimes need to be approximated. For instance if you try typing in the shell:

``` {code-block} python

>>> 0.1 + 0.2
```

The result will be:

``` {code-block} python

>>> 0.1 + 0.2

0.30000000000000004
```

Often this is not a problem, but it should be kept in mind, that float are always approximations!

```` {admonition} **Important:** Testing floats for equality
:class: important
One special rule with floats in programming is that you **never test for equality with floats** . So never use the condition _"when x is equal to y"_ with floats, because a minute difference in how the float is stored can result an inaccuracy, making this condition False when you expected otherwise. This may not even be visible when you print it, but can still cause two variables to be different according to the computer while you expected them to be the same. For example: adding 0.1 several times and then checking whether it is equal to 10.0 might fail because the actual result is approximated by the computer as 9.99999999 when it passes the 10. So always test for smaller than (<) or larger than (>). You can also use "smaller or equal to"(<=) and "larger or equal to"(<=), but do not forget that a floating point variable is always an approximation due to the binary storage limitations (which is different from a decimal notation), so it may be off by a small value. A way to avoid it is to test for closeness:

``` {code-block} python
:caption: Closeness test of a float

# Test for equality with floats
eps = 1e-7        #value depends on scale you’re looking at
if abs(x - y) < eps:
    print("x is equal to y")
```

Note that you will learn more about condition checking (with the {python}`if` statement used in the example above) in the next chapter.
````

Floating point values can also be rounded off using the {python}`round(x)`or {python}`round(x, n)`function. With the second argument {python}`n`, you can specify the number of decimals. When the second argument is not used, the result will be rounded off to the nearest whole number and converted to the type integer automatically.

``` {code-block} python

>>> round(10 / 3)
3
>>> round(10 / 3, 4)
3.3333
>>> round(10 / 3, 0) # Explicitly specify zero decimals lets round return a float
3.0
```



``` {admonition} **Extra:** Try for yourself
:class: tip
Try adding 0.1 to a variable for more than 1000 times (use a for-loop or while-loop, see next chapter) and check the variable value to see this effect.
```

### Int: Variable type for whole numbers
Integers are variables used for whole numbers. They are used for example as counters, loop variables and indices in lists and strings. They work similar to floats but division results will be of the type float. For example:

``` {code-block} python

a = 4
b = 5
c = a / b
d = a // b
print(c)
print(d)
```

In this example, the first print statement will print 0.8, but the second statement prints 0. The difference, as mentioned before, is the difference between regular division ({python}`/`) and integer division ({python}`//`). The former returns a float, whereas the latter returns an integer. Note also that with integer division, the result is always rounded down.

A useful operator, commonly used with integers, is the '%' operator. This operator is called the modulo function, and calculates the remainder of a division. For example:

``` {code-block} python

27 % 4 = 3
4 % 5 = 4
32 % 10 = 2
128 % 100 = 28
```

So to check whether a number is divisible by another, checking for a remainder of zero is sufficient:

``` {code-block} python

if a % b == 0:
    print("a is a multiple of b")
```


You can convert integers to floats and vice versa (since they are both numbers) with the functions {python}`int()`and {python}`float()`:

``` {code-block} python

a = float(i)
j = int(b)         # Conversion cuts of behind decimal point
k = int(round(x))  # Rounded off to nearest whole number
                   # ..and then converted to an integer type
```

The {python}`int()`function will cut off anything behind the decimal point, so {python}`int(b)`will give the largest integer not greater than b (in other words, it rounds down). These functions {python}`int()`and {python}`float()`can also take strings (variables containing text) as an argument, so you can also use them to convert text to a number like this:

``` {code-block} python

txt = "100"
i = int(txt)
a = float(txt)
```

Note the different functions related to division in the example below:

``` {code-block} python

n = 20
i = 3
a = n / i
print("a =",a)

j = n // i       # floor division
k = int(n / i)   # rounded down and converted to int
m = round(n / i) # rounded to nearest integer value
print("j,k,m =", j, k, m)
```

The output of this program will be:

``` {code-block} python

a = 6.666666666666667
j,k,m = 6 6 7
```

As we can see from the missing decimal points in the second output line, the variable j, k, m all are integers. This can also be verified in the shell using the {python}`type()`function, which prints the type of a variable:

``` {code-block} text
>>> type(m)
int
```

### Complex numbers
Python has complex numbers built-in as a standard type. In many other languages one would have to treat this as two float numbers, the real part and the imaginary part, but in Python the {python}`j`directly after a number signals an imaginary art and will change the resulting type to complex.

``` {code-block} python

c = 3 + 4j
print ("Length of", c, "is", abs(c))
```

Will give the following output:

``` {code-block} text
Length of (3+4j) is 5.0
```

To access the different components, use the following method:

``` {code-block} python
c = 3 + 0j
a = c.real
b = c.imag
print("c has", a, "as real part and", b, "as imaginary part")
```

Will give the following output:

``` {code-block} text
c has 3.0 as real part and 0.0 as imaginary part
```

All other operations work as expected:

``` {code-block} text

>>> e  = 2.718281828459045
>>> pi = 3.141592653589793
>>> e ** (1j * pi)
(-1+1.2246467991473532e-16j)
```

Which demonstrates Euler's equation, and also shows the rounding off problems in the imaginary part, which is practically zero. Both e and pi were binary approximations, as are all floats and complex numbers.

## Assignment and implicit type declaration
A variable is a reference by name to a memory location with a value and a type. You define a variable when you assign a value or expression outcome to it. This expression also determines the type of the new variable. The assignment statement is very straightforward:

`````{admonition} The assignment statement
An assignment statement stores the outcome of evaluating an **[❶]{.tudblue}** `expression` in computer memory that can be referenced by the name **[❷]{.tudblue}** `variablename`.

````{div} text-center
``` {raw} html
:file: ../images/assignment.svg
```
````
The expression can be anything from a simple literal value (a fixed value such as a number or a line of text), another variable, to an equation or a function call.
`````
An assignment statement is executed in the following order:
1. Evaluate the **expression**, and store the result in memory.
2. Point the (new) **variable name** to the area of memory created in step 1.

The type and value of the (new) variable is determined by the expression. Take for instance the following example:
``` {code-block} python
   p0_isa = 101325.0
```
In this example the code tells the computer that in the computer's memory a variable has to be created with the name {python}`p0_isa`. (If the variable name already exists, it will be just be overwritten by the result of the expression at the end.)

To do this, the computer first evaluates the expression on the right side of the `=` sign to see what the type of this variable has to be. It could for example be a floating point value (float type) or a round number (integer type), a series of characters (string) or a switch (boolean or logical); **the outcome of the expression determines the type of the variable**. It then reserves the required number of bytes, stores the type and the name. If the name already exists, then this old value and type are cleared after the expression is evaluated.

The computer evaluates the expression. The outcome is stored in memory and can be used later in other expressions by using the variable name on the left side of the equals sign. To do this, the computer saves the name in a table associated with this module. This table contains a mapping of all variable names, each combined with a reference to a computer memory address. This address is where the type of each variable and their actual contents are stored. 

For the assignment statement {python}`p0_isa = 101325.0`, this table would look something like:
``` {list-table}
* - **name**
  - **memory address**
* - 'p0_isa'
  - 1625981072
```
The actual variable that holds the value (e.g., `101325.0`) is stored in computer memory (e.g., at location 1625981072), together with information about its type (e.g., {python}`float`).

````{admonition} **Extra:** Inspecting variables in Python
:class: .simple .tip

In Python, everything (variables, but also functions, external libraries, and much more) is stored in memory in the same way: *everything is an object*, with an **ID** (the memory address where it is stored), a **type** (integer, float, string, function, ...), and a **value** (the actual data that the object holds). You can learn more about each object with the following three functions that come with Python:
- Getting the memory address (**ID**) of an object:
    ``` {code-block} python
    print(id(p0_isa)) # will print 1625981072
    ```
- Getting the **type** of an object:
    ``` {code-block} python
    print(type(p0_isa)) # will print float
    ```
- Getting the **size in memory** that the object occupies (in bytes):
    ``` {code-block} python
    import sys
    print(sys.getsizeof(p0_isa)) # will print 24
    ```
````

## Expressions
In an assignment statement, the expression is everything to the right of the equals (`=`) sign. The expression can be anything from a simple literal value (a fixed value such as a number or a line of text), another variable, to an equation or a function call. In the subsections below we'll look at the most often-used expressions.

### Literal values and single variables
The simplest expressions refer to only a single value. These can be literal expressions; values written directly in code, such as `42`, `"shrubbery"`, or `True`. They can also be references to existing variables, e.g., {python}`b = a`. The table below gives a couple of examples.

``` {list-table}
:header-rows: 0
* - {python}`a = 4.5`
  - will: **(1)** create a float with value 4.5, and **(2)** point variable name `a` to it
* - {python}`i = 100`
  - will: **(1)** create an integer with value 100, and **(2)** point variable name `i` to it
* - {python}`total = 0`
  - will: **(1)** create an integer with value 0, and **(2)** point variable name `total` to it
* - {python}`txt = "ea"`
  - will: **(1)** create a string containing{python}`"ea"`, and **(2)** point variable name `txt` to it
* - {python}`txt2 = txt`
  - will: point variable name `txt2` to the same variable in memory as previously defined variable `txt`
```

### Number operations
More elaborate expressions combine two or more previously existing variables and/or literal values with a *mathematical operator*, which can be any of the following:
``` {list-table}
:header-rows: 0
* - {python}`+`
  - Addition
* - {python}`-`
  - Subtraction
* - {python}`*`
  - Multiplication
* - {python}`/`
  - Division
* - {python}`//`
  - Floored or integer division (rounded off to lower round number)
* - {python}`%`
  - Modulo, remainder of division
* - {python}`**`
  - Power operator{python}`x**y`is x to power y, so{python}`x**2`is x2
* - {python}`-x`
  - Negated value of x
* - {python}`+x`
  - Value of x with sign unchanged
```
In addition, programming languages like Python provide what are called **in-place operators**, which modify the assigned variable directly, based on its previous value and the outcome of the expression on the right-hand side. Some examples:
``` {list-table}
:header-rows: 0
* - {python}`i = i + 1`
  - will: **(1)** calculate the result of{python}`i + 1`, store it in a new integer, and **(2)** point variable name `i` to it
* - {python}`i += 1`
  - equal to previous line, but now with in-place operator `+=`
* - {python}`total = total - i`
  - will: **(1)** calculate the result of{python}`total - i`, store it in a new integer, and **(2)** point variable name `total` to it
* - {python}`total -= i`
  - equal to previous line, but now with in-place operator `-=`
```
Here it should be noted that a statement such as {python}`i = i + 1`may seem mathematically incorrect, but in programming this simply means that the expression {python}`i + 1`is evaluated with the old value of {python}`i`, after which the variable {python}`i`is updated to point to the result of the expression. This order of actions basically means that  '=' means 'will become' instead of 'is equal to'. All mathematical operators above also have an in-place equivalent (`*` -> `*=`, `//'` -> `//=`, etc.).

### Compound expressions and execution precedence
The section above illustrated how different numerical operations can be performed on pairs of values. In this way, simple mathematical equations can be evaluated. This can be extended to more complicated expressions by combining multiple values, variables, and operators. For example:
``` {code-block} python
    :linenos:
    :emphasize-lines: 6
    CD = 0.1
    rho = 1.225
    V = 125.0
    S = 20.0

    D = CD * 0.5 * rho * V**2 * S
```
Here, the mathematical expression on line 6 combines four variables, one literal value (`0.5`), four multiplications, and a power operator. The operator precedence works in the same way as you are used to for mathematical equations. The table below gives the mathematical operations in order of precedence.
``` {list-table}
:header-rows: 1
* - Operator
  - Description
* - `(expression)`
  - Parenthesized expression. Inner expression is evaluated first. Its outcome is then used in the outer expression
* - `**`
  - Exponentiation (power operator)
* - `+x`, `-x`
  - Positive, negative value
* - `*`, `/`, `//`, `%`
  - Multiplication, division, integer/floor division, remainder
* - `+`, `-`
  - Addition and subtraction
```

### String/list concatenation
The addition (`+`) and multiplication (`*`) operators can also be used in combination with lists and strings. In this case they implement concatenation of two lists/strings, or concatenation of several times the same list/string. Some examples:
``` {list-table}
:header-rows: 0
* - {python}`txt = "ea" + "sy"`
  - will: **(1)** evaluate the expression{python}`"ea" + "sy"`, store the result ({python}`"easy"`) in a new string, and **(2)** point variable name `txt` to it
* - {python}`series = [1, 2, 3]`
  - will: **(1)** create an empty list, and **(2)** point variable name `series` to it
* - {python}`series = series + [i]`
  - will: **(1)** create a new list, containing the contents of `series` , appended with an additional element{python}`i`, and **(2)** point variable name `series` to it
* - {python}`s = 'a' * 3`
  - will: **(1)** create a string containing three times the letter a: `aaa`, and **(2)** point variable name `s` to it
```

### Booleans and logical expressions
Booleans (or logicals) are two names for the variable type in which we store conditions. You can see them as switches inside your program. Conditions can be either {python}`True`or {python}`False`, so these are the only two possible values of a logical. Mind the capitals at the beginning of {python}`True`and {python}`False`when you use these words: Python is case sensitive. Examples of assignments are given below:

``` {code-block} python

found = False
prime = True
swlow = a < b
outside = a >= b
swfound = a == b
notfound = a != b  # ( !=  means: not equal to)
outside = x < xmin or x > xmax or y < ymin or y > ymax
inside = not outside
out = outside and (abs(vx) > vmax or abs(vy) > vmax)
inbetween = 6.0 < x <= 10.0
```

Conditions are a special kind of expression used in statements like {python}`if`and {python}`while`to control the flow of the execution of the program. In the above statements, often brackets are used to indicate that it is a logical expression.


``` {admonition} NB: Testing equality vs assignment
:class: attention
To test whether two variables are the same, you have to use two equals signs ({python}`==`). This is easily confused with the assignment statement, which uses a single equals sign ({python}`=`)! In most cases, when you confuse these two, your program will still run, but the results will obviously not be what you expect! So remember: Two equals signs will check the condition and one equals sign assigns an expression to a variable name.
```



``` {admonition} Extra: Alternative syntax for 'not equal to'
:class: tip
For "is not equal to"both != as well as <> can be used, but != is preferred.
```


With combined conditions with many “and”, “or” and “not” statements use brackets to avoid confusion:

``` {code-block} python

not((x > xmin and x < xmax) or (y > ymin and y < ymax))
```

You can use logicals as conditions in {python}`if`and {python}`while`statements:

``` {code-block} python

if inside:
    print("(x,y) is inside rectangle")

while not found:
    i = i + 1
    found = (a == lst[i])
```

Note that {python}`if inside`basically means: {python}`if inside == True`and similarly {python}`while not found`means {python}`while found == False`. This is why Booleans are never compared with {python}`True`or {python}`False`as this serves no function (for more information on {python}`if`-statements, see section  {ref}`link <sec:34>`, for {python}`while`-statements, see section  {ref}`link <sec:36>`).

## Storing multiple values together: collection types
### Strings: Sequence of characters for textual data
### Lists: An ordered collection of items
### Tuples: An immutable list
### Dictionaries: Key-value map collection
### Sets: Unordered collection of unique elements
## Explicit type conversion
## Mutable and immutable types
## Some useful built-in functions
## Useful methods of collection types






Example assignment statements for the four main types (which will be discussed in detail in the following sections):

Integers, only whole numbers, using digits and the sign:

``` {code-block} python
:caption: Integers

i = 200
a = -5
```

Floats, contain a decimal point or "e"to indicate the exponent of the power of 10:

``` {code-block} python
:caption: Floating point values

inch = 2.54
ft = .3048
lbs = 0.453592
spd = 4.
alt = 1e5
```

Logicals:

``` {code-block} python
:caption: Logicals

swfound  = True
alive    = False
forward  = (v > 0.0)
onground = h <= 0.0 and abs(v) < eps
running = (forward or alive) and not onground
```

Strings (starting and ending with single or double quotes):

``` {code-block} python
:caption: Strings

name = "Ian " + "McEwan"
txt = "I'm afraid I can't do that, Dave."
s   = 'HAL'
```

Python even allows multiple assignments in a single line, when the values are separated by a comma:

``` {code-block} python

a, b, c = 1.0 , 3.0 , 5
a, b = b, a  # swap two variables
```

What really happens is that the expression first becomes a type of list (a tuple to be exact) which is then unpacked. The example below shows that this principle also works with a list, which is defined by a series of variables within square brackets:

``` {code-block} python

lst = [9 , 2 , 5]
a, b, c = lst
```