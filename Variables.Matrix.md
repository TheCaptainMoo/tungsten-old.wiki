# About - Matrix
A Matrix (Array) is a typeless collection of values.

# Applying A Matrix
Full Code Example
```c++
$ <System>;
$ <Variables.Matrix>;

/*  Matrices are created using either the 'mat' or '#[]' keyword */
mat names <[Joe], [Steve], [Billy]>;
/* Note: All values must be enclosed in '[' ']' */
#[] ages <[30], [72], [47]>;

print names<0> [ is ] ages<0> [ years old.];
/* Output: Joe is 30 years old. */
```
```c++
$ <System>;
$ <Variables>;
$ <Variables.Matrix>;

=> string name;
/* name: Billy */
=> string age;
/* age: 20 */

/* Variables can also be inserted into matrices */
mat person <name, age>;

print person<0> [ ] person<1>;
/* Output: Billy 20 */
```

# Current Limitations
As the Matrix is a new feature, there are current limitations such as:
- Variables cannot be used for matrix positions e.g.
```c++
mat names: <[Joe], [Carl]>;
int index: 0;
print names<index>;
/* No Output */
```
- Matrices are only 1 Dimensional