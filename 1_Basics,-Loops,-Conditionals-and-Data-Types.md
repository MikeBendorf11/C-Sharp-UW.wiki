**General Structure.-** Assembly->dll(s)->namespace(type)->methods->properties

- No need of includes, libraries come with Windows system already
- Namespaces are enclosing classes
- Classes don't have to match the name of the file


**Directives.-** are like includes, but it's purpose it's shortening the amount of code. 

	using System; 
 	class myClass{
		/*Instead of System.Console.W...*/
		Console.WriteLine(...);

	using C=System.console;
	class myClass{
		/*Instead of System.Console.W...*/
		C.WriteLine(...);

#### LOOPS AND CONDITIONALS

**Conditional switch.-** can use strings as condition(with quotes). can use go to(instead of break) to execute a condition and jump into another. Also called fall through

>It is possible to define a variable inside a for loop

**foreach.-** similar as enhanced for. Works with collections that implement the IEnumerable interface and it cannot be used to initialize the values of the array. 

			foreach (string val in myArray)      
				Console.WriteLine(val);
 
**goto.-** make use of labels. Similar to the scope of variables and blocks/loops. Can jump out or within the block, but not into a block. Definition must be under current or parent block. 

			//label definition(jump here). Note colon
			NowhereElseToGo: 	
			//goto call
			goto NowhereElseToGo; 




#### PRIMITIVE TYPES AND STRINGS

			//int, double are aliases for structures
			int index = new int(); //assigns default index=0 already
			1/3.0;			// No decimals means int

- The VS Project Properties checked and unchecked can throw exceptions for  overflow and underflow cases during primitive type operations 

			checked { 
    			A += 1000000; 
		 		B = B * A;  

- The Fields PositiveInfinity, NegativeInfinity, and NaN are IEEE patterns. IEEE fields are not even across languages

			0/0, &-& = NAN // (and others)
			1/-Infinity = 0

- (%) Remainder Standard is not consistent with IEEE, for that we have the method Math.IEEE Remainder or the formula

		result = dividend – n * divisor;

**Decimal.-** (124bits, more precision than float and double) Used for most applications involving non-integral data types, particularly when the calculations involve money. Is an attempt to correct C and C++ traditional deficiency for financial applications.

			// has to include the m
			decimal x = 55.23m;

> Chars are defined with single quote	

**Strings.-** They are immutable, cannot change its contents but create a new string literal. Strings are not terminated with a '\0', so they are just the length of chars and nothing else ??

- Equality operators (==, !=) work with basic string comparison

			//string is an alias for the class System.String
			string myNewStr = oldStr.toUpper();

> Use instead of \r\n to make the end of line compatible across different platforms

			String myEndOfLine = Environment.NewLine;

> Immutable strings can be much slower when creating  multiple strings. The StringBuilder and StringWriter classes are a faster solution when the string has to be manipulated or recreated multiple times

- Same as C, arrays are references(pointers) which can be passed to methods for alteration. Arrays don't need the ref word [see OOP]()

- Multidimentional arrays:

			int[] one; 
			int[,] two; 
			int[,,] three;

- Jagged arrays = arrays of arrays



