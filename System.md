# Activate
Activates different components for use in the script. Used only at the start of the script. 
```c++
$ <System>;
$ <Variables>;
/* This allows for both System methods and Variables to be used. */
```


# Print
Displays data with the addition of a new line.
```c++
$ <System>;

print [This is some data];
/* Output: This is some data */
```
```c++
$ <System>;
$ <Variables>;

string var1: [Moo];
print var1 [ is cool];
/* Output: Moo is cool */
```


# Printin
Displays data inline.
```c++
$ <System>;

printin [tungsten is];
printin [ really cool];
/* Output: tungsten is really cool */
```
```c++
$ <System>;

printin [this is];
print [ on the same line.];
printin [but this is not];
/* Output: this is on the same line. */
/*         but this is not */
```


# While Loops
Loops through lines 'a' to 'b' **while** a condition is met.
```c++
$ <System>;
$ <Variables>;

int age: 0;
while <age <= 2>{
   print age;
   update int age: (age + 1);
}
/* Output: 0 */
/*         1 */
/*         2 */
```
```c++
$ <System>;
$ <Variables>;

bool thing: false;
int num: 0;

/* Note: Expressions must start with capitals. E.g. True & False NOT true & false */
while <thing != True>{
   print num;	
   if <num == 2>{
      update bool thing: true;
   }
   print thing;
   update int num: (num + 1);
}
/* Output: 0 */
/*         False */
/*         1 */
/*         False */
/*         2 */
/*         True */
```

# If Statements
Executes lines 'a' to 'b' **if** a condition is met.
```c++
$ <System>;
$ <Variables>;

=> int num;
if <num == 12>{
   print [This number is 12];
}
/* num: 12 */
/* Output: This number is 12 */

/* num: 100 */
/* No Output */
```
```c++
$ <System>;
$ <Variables>;

print [What is your favourite flavour of icecream?];
=> string flavour;
print flavour [ is my favourite too!];

if <flavour == [Blue berry]>{
	print [NO WAY];
}

if <[Blue berry] == flavour>{
	print [YES WAY];
}
```



# Functions
Executes lines 'a' to 'b' when called, passing through given parameters.
```c++
$ <System>;

/* Note: Functions need at least 1 parameter to run. */ [Subject To Change]
funct hello <n>{
   print [Hello there];
}

hello <[1]>;
/* Output: Hello there */
hello <>;
/* Output: Hello there */

/* When calling functions with 'no' parameters, the arguments can be left blank to give the same result. */ [Subject To Change]

```
```c++
$ <System>;

/* Note: Parameters do not require the 'Variables' namespace */
funct person <name, age>{
   print name [ is ] age;
}

/* Note: All arguments must be surrounded in [] to ensure proper formatting, */
person <[Jeremy], [22]>;
/* Output: Jeremy is 22 */
person <[Moo], [207]>;
/* Output: Moo is 207 */
```