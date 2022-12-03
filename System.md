# Activate
Activates different components for use in the script.
```c++
$ <System>;
$ <Variables>;
/* This allows for both System methods and Variables to be used. */
```


# Print
Displays data with the addition of a new line.
```c++
print [This is some data];
/* Output: This is some data */
```
```c++
string var1: [Moo];
print var1 [ is cool];
/* Output: Moo is cool */
```

# Printin
Displays data inline.
```c++
printin [tungsten is];
printin [ really cool];
/* Output: this is really cool */
```
```c++
printin [this is];
print [ on the same line.];
printin [but this is not];
/* Output: this is on the same line. */
/*         but this is not */
```

# 