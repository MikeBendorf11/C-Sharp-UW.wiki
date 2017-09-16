#### General Structure

Assembly->dll(s)->namespace(type)->methods->properties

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

**Properties.-** They are either settable, gettable or both, meaning you can assign to or get a value from them

	/*Use instead of \r\n to make the end of line compatible across different platforms*/
	String myEndOfLine = Environment.NewLine;

**Variables** 

	/*Instance method ex.*/
	string str = myInt.ToString();

	/*Static method ex.
	 *Note int is alias for class System.Int32*/
	int i = int.Parse(myStr); 

- Static must be prefaced with the name of the class
- int index = new int(); assigns default index=0 already 
- all interfaces begin with the capital letter
- interfaces, enumerations, and delegates ??

As in C or C++

- Chars are defined with single quote
- No decimals means integer (1/3.0)

Unlike C or C++

- Strings are not terminated with a '\0', so they are just the length of chars and nothing else ??
- Strings are immutable, cannot change its contents but create a new string literal

.

	//string is an alias for the class System.String
	string myNewStr = oldStr.toUpper();
	//int, double are aliases for structures

**Maths and numbers**
Checked and Unchecked.- Checks or ignores for overflow/underflow number limits

Float belongs to Structure called Single

	0/0 or &-& (and others) = NAN
	1/-Infinity = 0

Fields PositiveInfinity, NegativeInfinity, and NaN are IEEE patterns. IEEE fields are not even across languages

(%) Remainder Standard is not consistent with IEEE, for that we have the method Math.IEEE Remainder or the formula

	result = dividend – n * divisor

DECIMAL(124bits, more than float and double)
Used for most applications involving non-integral data types, particu-larly when the calculations involve money. Is an attempt to correct c and c++ traditional deficiency for financial applications.

		// has to include the M
		decimal x = 55.23m;

Equality operators (==, !=) work with basic string comparison



Conditional switch.- can use strings as condition(with quotes). can use go to(instead of break) to execute a condition and jump into another. Also called fall through

For loop.- can define variable inside the for loop

foreach.- similar as enhanced for. works with collections that implement the IEnumerable interface. Cannot be used to initialize the values of the array. 

	foreach (string val in myArray)      
		Console.WriteLine(val);
 
goto.- make use of labels. Similar to the scope of variables and blocks/loops. Can jump out or within the block, but not into a block. Definition must be under current or parent block. 

	//label definition(jump here). Note colon
	NowhereElseToGo: 	
	//goto call
	goto NowhereElseToGo; 

page 84

Classes are reference types(reference on the stack points to the heap); structures are value types(allocated on the stack).

Stack.- quick access. memory space that can be anticipated before runtime. ex.int, double, long (stored ON the stack)

Heap.- slow access. Variable size allocation during execution. ex. We don't know how long the string value will be (stored IN the heap). The reference(sort of pointer) to the string was stored on the stack meanwhile

Classes are initialized to null, structures are initialized to 0

Multidimentional arrays:
	int[] one; 
	int[,] two; 
	int[,,] three;

Jagged arrays = arrays of arrays

PAGE 97

static readonly - used for fields(variables declared outside of the class), evaluated at runtime  

const((constant) implicitly static and evaluated at compile time). Can be a local variable. 

**ref.-** (similar to out but here doesn't have to be initialized)A sort of a pointer that allows to modify variables from another method. Ex. console will write 55. ref has to be used on method call and declaration. 

	static void Main(){ 
        int i = 22; 
        AlterInteger(ref i); 
        Console.WriteLine(i);} 
	static void AlterInteger(ref int i){ 
        i = 55;}

same as C, arrays are references(pointers) which can be passed to methods for alteration. no need for ref word unless we want to modify the array declaration itself. 

params.- a way of creating an array, when calling a method

- keep locally used arrays inside of methods. This is opposed to making them static fields

Structs fields have to be defined as public so they can be used outside of the structure

Try, catch, throw and finally is same as Java. Finally always get's executed even if exception is thrown. Finally is useful for when exceptions are handled within methods, one use is to make the finally clause execute clean up code.  

TryParse(in str, out str).-returns false if input not a number 

	struct Date { 
    	public int year, month, day; 
	 

Structs are directly store on the stack, Class(structs) are a reference on the stack but stored in the heap

Only references(like String or Class) can be initiated to null

both instance and static methods can access other instance and static methods and fields, the thing is for what reason and functionality??. As a general rule for now instance access instance and static, and static access static. 

Base class - (similar to Object class in Java)

page 132