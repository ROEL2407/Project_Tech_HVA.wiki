# Frontend
Voor frontend heb ik 3 hoofdstukken gelezen:

**Chapter 4: Data Structures: Objects and Arrays**

Numbers, Booleans, and strings are the atoms that data structures are built from.

Strings can have any length.
An array is written as a list of values between square brackets, separated by commas.

example:
![](https://github.com/ROEL2407/Project_Tech_HVA/blob/master/images/frontend_reading/Knipsel.PNG)

The first index of an array is zero, not one. So the first element is retrieved with listOfNumbers[0].

The two main ways to access properties in JavaScript are with a dot and with square brackets. 

When using a dot, the word after the dot is the literal name of the property.
When using square brackets, the expression between the brackets is evaluated to get the property name.

Values of the type object are arbitrary collections of properties. One way to create an object is by using braces as an expression:
![](https://github.com/ROEL2407/Project_Tech_HVA/blob/master/images/frontend_reading/Knipsel2.PNG)

Methods:
pop		= Remove elements at the end of an array.
push		= Add elements at the end of an array.
shift		= Add elements at the front of an array.
unshift	= Remove elements at the front of an array.


Operators:
delete	=  Deletes a string in a list/array.
in		=  Shows if that object has a property with that name.

Functions:
.keys		=  Shows all strings in a list/array.
.assign	=  Copies all properties from one object into another.

Bindings:
let		= Can be used to keep track of a changing number by changing 
    the value the binding points at.
const		= Can’t be changed and will continue to point at the same object, 
    the contents of that object might change.

Correlation:
-1		= perfectly related but they are opposites
0		= not related
1		= perfectly related and the same

Common array loop:
![](https://github.com/ROEL2407/Project_Tech_HVA/blob/master/images/frontend_reading/Knipsel3.PNG)

Values of type string, number, and Boolean are not objects, and though the language doesn’t complain if you try to set new properties on them, it doesn’t actually store those properties. Such values are immutable and cannot be changed.

Math:
calculates sum with the following functions
Math.max (maximum)
Math.min (minimum)
Math.sqrt (square root)

