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

**ref.-** (similar to out but here doesn't have to be initialized)A sort of a pointer that allows to modify value types from another method. Ex. console will write 55. ref has to be used on method call and declaration. 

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
	 

**Structs.-** are directly store on the stack, fields are always initialized to zero or null

- The new operator initializes all values to zero or null(strings). Fields can not be initialized to something else than these, not even with constructor

- You can always create an array of a structure type because structures always have a parameterless constructor

- Arrays are always references, even if they are located inside structures  user interface objects such as buttons or dialog boxes

-Instances of structures require less memory and less overhead than instances of classes, and require much less activity when arrays are  involved

- Used for ex. when working with disk files or 
- do not allow inheritance

**Classes.-** are a reference on the stack but stored in the heap. Fields can be initialized to any value. 

- the new operator, is required to create a new instance. Creates a reference on the stack and allocates space on the heap

- Arrays based on classes are initialized to null and must be created with another new expression. Only then is memory allocated for each element and the 
fields are initialized. 

- Both instance and static methods can access other instance and static methods and fields, the thing is for what reason and functionality??. As a general rule for now instance access instance and static, and static access static. 

Base class - Object same as Java
Virtual.- Keyword used for allowing other methods to override the current
Override.- Overriding method has to contain the same keywords(ex. public) and parameters

**Constructors.-** Have the same name as the class and have no return value. 
- Fields can be initialized outside the constructor
- Creating paremeterless constructors are not possible in structures
- Parametered constructors are possible on both classes and structures
- For classes, creation of uninitialized arrays is a choice 
-  Be very cautious when calling instance methods from constructors??? for now when calling a method from constructor, make sure this method is static. 

> Static methods or fields will initialize previous to any instances, because (for ex.) instances have to be created from the main class 

Constructor initializer:

	//ex. of a method that overrides the date(year, month, day) method
	//Allow to set a specic year for a default January 1st
	//date(year,monthday) will be called first
	public Date(int year) : this(year, 1, 1)
 
== equality operator
.Equals(myClassObj) //equals method

- Methods can change fields of classes(reference types) but not fields of structures(value types). 
- When sent to the method, the copy of the value type is called bitwise copy



**Keywords.-** Static, Public and private(access modifiers), read-only
> the property static (when used with fields) means each object creates its own copy; or the same copy for every object. When used with methods, it becomes more of an access modifier.
 
-  A static method cannot refer to an instance field in the same class 
or structure, and cannot call an instance method
- If nothing is specified then private is the default
- Read-only can be used on instance fields. It causes that values will only be assigned by using constructors
- Constants are inherently static

**Properties.-** A new approach to the traditional setter and getter methods. 

		public int Year{ 
	    	set { 	//exeception handling here
        			year = value; 		} 
    		get {  	return year;     } 		} 

- instance fields should always be private, and that public access to these private fields should be through public properties that guard against invalid values
-  Public properties always have capitalized names; private fields often have names that begin with lowercase letters, or perhaps underscores

The class constructor are now able to set the properties rather than the fields(traditional way)

		//this.year=year;	//before
		Year = year;		//with properties

- Properties are often considered characteristics of an object, whereas methods often perform actions.

When a property needs to access an specific member of an array it can be done simply like this. It will NOT return the whole array. 
			
		public static string[] MonthNames { 
	    	get { 
        		return strMonths; 
	  
Indexer.- looks a bit like a property but returns an object from classes or structures that store collections of items. 

		public int this[string str] { 
    		get { 
        		switch (str.ToLower()) { 
		        case "year": return Year; 
		        ... 
		        default: throw Exception.... 

INHERITANCE

Multiple inheritance is not supported???

	class ExtendedDate: Date 

- Contains all the non private methods, properties and fields

Constructors are not inherited unless a `constructor initializer` is used. Similar to `super` in java
		
		//Will call a method from base class with same params
 		public ExtendedDate(int year, int month, int day) : 
                 base(year, month, day) 

A constructor with no explicit constructor initializer automatically executes the parameterless constructor in the base class first. If a constructor includes a constructor initializer (either base or this) then that constructor is executed.

Protected.- Allows access to same and child classes

page 161

