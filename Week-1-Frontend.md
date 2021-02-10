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

**Chapter 13: JavaScript and the browser**

HTTP: Hypertext Transfer Protocol
TCP: Transmission Control Protocol

A TCP connection works as follows: one computer must be waiting, or listening, for other computers to start talking to it. To be able to listen for different kinds of communication at the same time on a single machine, each listener has a number (called a port) associated with it. Most protocols specify which port should be used by default. For example, when we want to send an email using the SMTP protocol, the machine through which we send it is expected to be listening on port 25.

WWW

web: refers to the fact that such pages can easily link to each other, thus connecting into a huge mesh that users can move through.

URL: Uniform Resource Locator

![](https://github.com/ROEL2407/Project_Tech_HVA/blob/master/images/frontend_reading/Knipsel4.PNG)


 An HTML document contains text, as well as tags that give structure to the text, describing things such as links, paragraphs, and headings.

The head contains information about the document, and the body contains the document itself. In this case, the head declares that the title of this document is “My home page” and that it uses the UTF-8 encoding, which is a way to encode Unicode text as binary data. The document’s body contains a heading ("<h1>", meaning “heading 1”—"<h2>" to "<h6>" produce subheadings) and two paragraphs ("<p>").

You can load ES modules in the browser by giving your script tag a type="module" attribute. Such modules can depend on other modules by using URLs relative to themselves as module names in import declarations.

Browsers severely limit the things a JavaScript program may do: it can’t look at the files on your computer or modify anything not related to the web page it was embedded in.
Isolating a programming environment in this way is called sandboxing. The program is harmlessly playing in a sandbox.
 
Browser war:
Mosaic -> few years -> Netscape -> Internet Explorer -> Mozilla Firefox -> Chrome and Safari

Chapter 14: The Document Object Model

DOM = Document Object Model

We call a data structure a tree when it has a branching structure, has no cycles (a node may not contain itself, directly or indirectly), and has a single, well-defined root. In the case of the DOM, document.documentElement serves as the root.

want to say something like “Get the second child of the sixth child of the document body”. It’d be better if we could say “Get the first link in the document”. Example:
![](https://github.com/ROEL2407/Project_Tech_HVA/blob/master/images/frontend_reading/knipsel5.PNG)


To add a child node to an element node, we can use appendChild, which puts it at the end of the list of children, or insertBefore, which inserts the node given as the first argument before the node given as the second argument.

Some element attributes, such as href for links, can be accessed through a property of the same name on the element’s DOM object. This is the case for most commonly used standard attributes.

If you make up your own attribute names, though, such attributes will not be present as properties on the element’s node. Instead, you have to use the getAttribute and setAttribute methods to work with them.

The querySelectorAll method, which is defined both on the document object and on element nodes, takes a selector string and returns a NodeList containing all the elements that it matches.

Note that styles usually need units. In this case, we have to append "px" to the number to tell the browser that we are counting in pixels (as opposed to centimeters, “ems”, or other units). otherwise it will be ignored

The way a document is displayed can be influenced by styling, both by attaching styles to nodes directly and by defining rules that match certain nodes. There are many different style properties, such as color or display. JavaScript code can manipulate an element’s style directly through its style property.




