This wiki page describes the Coding Conventions of Xournal++, if you use an IDE, you may find a formatter configuration for your IDE in development/coding-conventions folder in main repo tree. If not, you may create one and push it.

This page is work in Progress, andreasb242, 16.04.2015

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


# Naming Conventions
## Class names
Class names contains no prefix, and are written CamelCase, starting with a uppercase latter

## Member names
Member names contains no prefix, and are written camelCase, starting with a lowercase letter

## Method names
Member names contains no prefix, and are written camelCase, starting with a lowercase letter
