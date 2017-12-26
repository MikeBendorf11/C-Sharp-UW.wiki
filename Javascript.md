SYNTAX

Variables can be created with or without the keyword var
Quotes of the same type messes with the code and need a backslash

	'It's alright' //wrong
	'It\'s alright' // right
	"We are the so-called 'Vikings' from the north." //right 

Everything ends up being an object when not "properly" initialized (Except for functions) There is a way to specify whether is number, boolean or string though.

	var x = 0; x = ""; x = false; 
	//instead of
	var x = Number(), x = String(), x = Boolean(); //respectively

>NaN(not a number) is a number and uninitialized objects are type undefined.

	typeof [1,2,3,4] = object
	//return string is useful when trying to find if type object is array
	[1,2,3,4].constructor = function Array() { [native code] }
	
.constructor means using which notation is the object constructed (ex. as an array)

Equivalent comparisons.- more equals signs are invalid
	==, ===  
	!=, !== 

- Add quotations for creating JSON objects in JS. And obj within an obj is defined by brackets
	myObj = {
	    "miles":30,
	    "cars": [{ "name":"Ford", 
        		"models":[ "Fiesta", "Focus", "Mustang" ] },
            	 {...

DOM
Document object model, means everything is a node
DOM has Document, Elements, Attributes, Events, Style
document.getElementById()

EVENTS
onerror.- (ex. onerror = myMethod(msg,url,l){..)sends a message, url and line number(in the code) to a method of your choice. It's an alternative to try catch
