This wiki page describes the Coding Conventions of Xournal++, if you use an IDE, you may find a formatter configuration for your IDE in development/coding-conventions folder in main repo tree. If not, you may create one and push it.

# File Conventions
The files are structured modular in sub folders. Each class consist of two files, a .cpp and a .h file (Even if C++ is used the files are always named .h, not .hpp).

if there is a small helper class (less than 100 lines of code) it may also be placed in the Parent class file.

The class- and filename have no prefix, so the filename and classname are the same.

File encoding is always UTF-8, without BOM.

To prevent header files are included twice, each header file should contain as first code line

```cpp
#pragma once
```
All current compiler support these construct, this is the modern equivalent of
```cpp
#ifndef MY_FILE_H 
#define MY_FILE_H
// some code
#endif
```

# Code formatting
## indentation
* Tabs are used for indentation, tabsize is 4.
* Curly braces are always placed on a new line and not indented
* Each if, for, while etc. are followed by curly braces, even if it only contains one line of code (because this is a common case for errors, e.g. search for "Apple goto fail bug")
* if, for, while etc. are followed by a spac, after the braced there is no space, e.g.

```cpp
if (a != b)
{
    doSomething()
}
```
* return needs no braces, e.g.

```cpp
    return a;
    return a != b;
```
**not**

```cpp
    return (a);
    return (a != b);
```
* Line width is 120 chars. The 80 char limit was historical for printing, printing is usually not used any more, and 120 Chars is even on small notebooks or tables readable, so it should be a good compromise.

* Declare only one variable at once, don't do something like ```int* x, y``` (x is a pointer, y not)
* Write the * of pointer to the type, e.g. ```int* x```, not ```int *x```

## Documentation
* Use doxygen / javadoc compatible documentation tags, e.g.
```cpp
/**
 * Documentation of i
 */
int i;

```


# Naming Conventions
## General
* Names are CamelCase
* No underlines are used
* Do not use unknown short names, e.g. ```int lnWidth``` is not clear without context, but ```int lineWidth``` is clear. Common short names should be used, e.g. ```int dpi``` is Ok, because it's a common shortcut.

## Class names
Class names contains no prefix, and are written CamelCase, starting with a uppercase latter

## Member names
Member names contains no prefix, and are written camelCase, starting with a lowercase letter

## Method names
Member names contains no prefix, and are written camelCase, starting with a lowercase letter

## Overload operators
Please don't use overload operators to extensive. Overload "==", "=" etc. are OK and usual.
But don't do unexpected things, a bad example I saw on another project:
```cpp
MyText x;
x << "SomeText";
std::string y;
y << x;
```
This example converts the encoding of the text to another, such Code is really unreadable for other developers.

## Common mistakes, please avoid them
### Intialize all members
All constructors should initialize all members, even if not all are used. If they are initialized in the body or the head makes no difference.

### check for NULL before delete
__Wrong:__
delete NULL is save. http://stackoverflow.com/questions/4190703/is-it-safe-to-delete-a-null-pointer
But always set the deleted pointer to ```NULL``` after delete, because if a deleted pointer is deleted again, the application may crashes, and because the destructor of the invalid object is called again it crashes in this example on the timer Object. This makes searching for errors hard!
```cpp
if (this->timer)
{
    delete this->timer;
}
```

__Right:__
Set the pointer to NULL after delete, this method is save, and if this in the destructor of a double deleted object it crashes at the right position (much easier for error searching)
```cpp
delete this->timer;
this->timer = NULL;
```
