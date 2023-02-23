# Java

## Basics

Java was created in 1995 by Oracle (started by Sun) on the basis of C++ in order to create a platform-agnostic programming language which would run similarly on different devices.

**Platform agnosticism on Java example**
- human code
- javac compiler
- byte code
- Java Virtual Machine (JVM)
- machine executes the code

### Variables
**Think of variables as boxes to contain a value of a defined type**

_**camelCase is conventional for variable naming in Java**_

### Declaration
`int number;`

### Initialisation
`int number = 7;`

`=` sets the value of the variable

### Data type
_Data type defines the content type, which the value of the variable may be of_

[Primitive datatypes](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html) can be in particular:
**integral/whole numbers** e.g.:
* byte 
* short
* int - 
* long 

**fractional numbers (floating-point literals)** e.g.:
* float - always set f after a number while initialsing
* double <br>

**conditions** e.g.:
* boolean - `true` or `false`

**texts** e.g.:
* String - string needs `""`; strings may be added with `+`
* char - character needs `''`

### Logic operators
```Java
boolean booleanTrue = true;
boolean booleanFalse = false;
System.out.println(booleanTrue && booleanFalse) // is false
```
**Logical And**
* `true && false` = false
* `true && true` = true
* `false && true` = false


### [Equality and Relational Operators](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/op2.html)
* `==`      equal to
* `!=`      not equal to
* `>`       greater than
* `>=`      greater than or equal to
* `<`       less than
* `<=`      less than or equal to

### String operators
The bit (as a minimal computer data unit) can only have the condition of _**1**_ or _**0**_
<br>
_Data type `String` dynamically utilises maximal 16 bits (see [UTF-16](https://en.wikipedia.org/wiki/UTF-16)) to transcript it into a human letter or digit (for a higher level language)_

### Array
An array is a data structure of multiple variables of the same type  <br>
```Java
int[] array = new int[3];
// 'new' declaration of a new instance of an array with exactly three integers
array[0] = 1
array[1] = 2
array[2] = 3
```

#### Multi-dimensional Array
_**A multidimensional array is an array of arrays. Each element of a multidimensional array is an array itself.**_ e.g.:

**3-dimensional array**
```Java
String[][][] data = new String[3][4][2];
```

Here, data is a 3d array that can hold a maximum of 24 (`3*4*2`) elements of type `String`.

***

### Cast 
 To cast is to interpret some value of a variable of some data type as another data type.

`double Number = (int) 8.8` -- the variable "Number" gets a (casted) value 8.8 of type integer. The value will always be rounded down.



***


## Hello World in Java
To set up a new java project in IntelliJ IDEA follow these steps:
- File - New Project
- Enter name 
- Select Maven
- JDK (Java Developer Kit) - download for JDK at first 

Newly started project contains a precoded method `main`
```Java
package org.example; // - which directory is it to find

public class Main { // - "file" Main 

    // main method is regularly run on the start
    public static void main(String[] args) { // String[] args - are the arguments (an Array of type String) 


        // here is the playground
        
        System.out.println("Hello world!");
    }
}
```
<br>
run Main.java to execute