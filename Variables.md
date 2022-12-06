# About - Variables
Please note that all variables are global and local variables do not currently exist. To avoid problems, use the 'delete' keyword to remove variables. 

# String
Creates a variable that represents an array of characters.
```c++
string words: [This is a string];
```
```c++
string words: [This is also a string];
print words;
/* Output: This is also a string */
```


# Integer
Creates a variable that represents an integer.
```c++
int age: 0;
```
```c++
int age: 3;
int age2: 16;
int age3: (age + age2);

print age3;
/* Output: 19 */
```


# Boolean
Creates a variable that represents a boolean.
```c++
bool awesome: True;
```
```c++
bool awesome: False;
print awesome;
/* Output: False */
```

# Typeless
Creates a variable that is unformatted.
```c++
/* The # refers to the variable storage & generates an unformatted variable */
/* Can also be written as 'var awesome: true' */
# awesome: true;
print awesome;
/* Output: true */

/* Typeless Variables can be converted using 'update' */
update bool moo: moo;
print moo;
/* Output: True */
```

# Delete
Deletes a variable that is stored in memory.
```c++
string name: [Billy];
int age: 71;

delete <name, age>;

string name: [Joe];
print name;
/* Output: Joe */
```
```c++
string name: [Billy];
int age: 71;

string name: [Joe];
/* Error: name already exists */
```
# Input
Allows user input to be stored in memory.
```c++
/* Freezes the program and creates a prompt where users enter data. */
/* Must be followed by type and variable name | Cannot have a typeless input */ [Subject To Change]
=> string name;
/* name: Joe */

print name;
/* Output: Joe */
```
```c++
/* Input can also be written as 'input' */
input int age;
/* age: 30 */

update int age: (age + 10);
print age;
/* Output: 40 */
```
# Update
Updates a variable that is stored in memory. 
```c++
string name: [Adam];
print name;
/* Output: Adam */

/* Note: Variables cannot be converted into typeless variables */ [Subject To Change]
update string name: [Steve];
print name;
/* Output: Steve */
```