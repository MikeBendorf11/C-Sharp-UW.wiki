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

####LOOPS AND CONDITIONALS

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




####PRIMITIVE TYPES AND STRINGS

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

- Same as C, arrays are references(pointers) which can be passed to methods for alteration. Arrays don't need the ref word [see OOP]()

- Multidimentional arrays:

			int[] one; 
			int[,] two; 
			int[,,] three;

- Jagged arrays = arrays of arrays


####EXCEPTIONS, REFERENCES

**Exceptions.-** Try, catch, throw and finally is same as Java. Finally always get's executed even if exception is thrown. Finally is useful for when exceptions are handled within methods, one use is to make the finally clause execute clean up code.  

TryParse(in str, out str).-returns false if input not a number 

	struct Date { 
    	public int year, month, day; 

**ref.-** A sort of a pointer that allows to modify value types from another method. (similar to out but pointed variable doesn't have to be initialized)
Ex. console will write 55. ref has to be used on method call and declaration. 

	static void Main(){ 
        int i = 22; 
        AlterInteger(ref i); 
        Console.WriteLine(i);} 
	static void AlterInteger(ref int i){ 
        i = 55;}

>ref is not needed for Strings

**params.-** a way of creating an array, when calling a method

			//this method
 			static int AddUpArray(params int[] arr) 
			//will be able to take something like this
			AddUpArray(22, 33, 55, 100, 10, 2)
		
> Keep locally used arrays inside of methods. Don't make them static fields
			/*Instance method ex.*/
			string str = myInt.ToString();

			/*Static method ex.
	 		*Note int is alias for class System.Int32*/
			int i = int.Parse(myStr); 

###OOP
- Static must be prefaced with the name of the class

- static readonly - used for fields(variables declared outside of the class), evaluated at runtime  

- const((constant) implicitly static and evaluated at compile time). Can be a local variable. 

- Both instance and static methods can access other instance and static methods and fields, the thing is for what reason and functionality??. As a general rule for now instance access instance and static, and static access static. 

**Stack.-** Quick access. memory space that can be anticipated before runtime. ex.int, double, long (stored ON the stack)

**Heap.-** Slow access. Variable size allocation during execution. ex. We don't know how long the string value will be stored ***IN*** the heap. The reference(sort of pointer) to the string was stored ***ON*** the stack meanwhile
	 

**Structures.-** Inherited from the `ValueType` class, they are directly stored on the stack and fields are always initialized to zero or null. They are used for ex. when working with disk files or user interface objects such as buttons or dialog boxes

- The structure class overrides the `Equals` methods, so the comparison is done with the actual values instead of the references. This is called *bitwise* equality test

- The `new` operator initializes all values to zero or null(strings). Fields can not be initialized to something else than these, not even with constructor

- You can always create an array of a structure type because structures always have a parameterless constructor

- Arrays are always references, even if they are located inside structures

- Instances of structures require less memory and less overhead than instances of classes, and require much less activity when arrays are involved

- do not allow inheritance

**Classes.-** are a reference on the stack but stored in the heap. Fields can be initialized to any value. The Base class is Object (same as Java)

- the `new` operator, is required to create a new instance. It creates a reference on the stack and allocates space on the heap

- Arrays based on classes are initialized to `null` and must be created with the `new` expression. Only then is memory allocated for each element and the 
fields are initialized. 


**Virtual.-** Keyword used to allow the current method to be overriden
 
**Override.-** Overriding method has to contain the same keywords(ex. public) and parameters. Use the `override` keyword on the overriding method. 

**new.-** used for writing the method with a different access(public, private), converting it to virtual, or change return type. Also known as hiding the base member

**base.-** used on the child class to be able to access the parent version of a method that has already been overridden 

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
 
			==			// equality operator
			a.Equals(myClassObj); //equals method

- Methods can change fields of classes(reference types) but not fields of structures(value types). 
- When sent to the method, the copy of the value type is called bitwise copy



**Keywords.-** Static, Public and private(access modifiers), read-only
> the property static (when used with fields) means each object creates its own copy; or the same copy for every object. When used with methods, it becomes more of an access modifier.
 
-  A static method cannot refer to an instance field in the same class 
or structure, and cannot call an instance method. They can create an instance object of the class they belong though. 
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

> Do C# programmers use more the words base and derived(classes) instead of parent and children???
> Child classes can use methods from parent classes but not otherwise, unless virtual methods are used. 
> A parent class will execute a method from the child only if the method has been overridden by the child

Upcasting.- When a parent is assigned a child, casting is implicit. 
		myDecimal = myDouble = myFloatN

Downcasting.- When a child is assigned a parent, parent casting has to be explicit
		myFloat = (float)myDouble = (Double)myDecimal  //or (float)Decimal???

- Classes casting is only allowed within a members of the same family

Object Type.- used to return properties, methods and type of an object
						//used for Object type
	Type typeObjVariable = anyObj.GetType();
						//used for classes, structs and others 
						= typeof(myClass); 
is.- similar as GetType() but returns true or false only
			//returns if we can apply foreach to class
			//IEnumerable interface include the foreach method			
			obj is IEnumerable 

The declared type of an object is known at compile time but the actual type only known at runtime

			ExtendedDate = new ExtendedDate;
			//declared	 //actual
			Object obj   = exdt;
			
> An array of obj Musician can include derived(children) objects, each one using the base constructor or adding to it, and they can also override other base methods  
	
	class Musician{ 
	   string strName; 

    	public string Name { 
        	get { return strName;  }	}
 
	    public Musician(string strName)		{ 
	        this.strName = strName; 	} 
		...

	class Violin: Musician { 
	    int numBrokenStrings; 
	    public Violin(string strName, int numBrokenStrings): base(strName) 
	    ...

	class PayTheMusicians { 
	    static void Main() { 
 				Musician[] musicians =  { 
	                new Musician("Leonard"),               
                	new Violin("Sydney, 10) 	};

OPERATORS
- 0perating overloading is much more common in structures than 
in classes, because structures deal more with numeric types
- Don't need a new modifier when declaring an operator that‘s already 
declared in an ancestral class
- Never declared as virtual
- op_Subtraction, method in the .NET Framework class library for classes with its own operators (ex. System.Decimal)
- Might also want to define operator(+,-,<,>,etc) methods as well as Add, Subtract, Multiply and Divide(Standard names) methods; so they can be used by scripting languages. Operator can be defined in terms of the Standard name or otherwise

GetHashCode.- Two objects that are equal according to the Equals 
method must return the same integer from GetHashCode.
implicit, explicit Keywords.- Can be used to declare casting and conversion operations.  

partial.- keyword used before declaring a class to allow the class completed among different files. An alternative to inheritance. 

A class can derive from only one other class, but a class (or structure) 
can implement multiple interfaces, which must be separated by commas.

- all interfaces begin with the capital letter

	class SuperDate: ExtendedDate, IComparable 

EVENTS

	static void Main(){
		//create instance of delegate then
		eventGenerator.sendEvents
		
		//register the handler/delegate with the event
		eventGenerator.typeOfEvent += myHandler;
		//this option calls for method myHandler bellow
		...
		//but could also do it using the delegate keyword (anonymous class)
		eventGenerator.typeOfEvent += delegate{
		//do something with the generator properties/args
		} 
		...

		//stop listening for events
		eventDelegate.typeOfEvent -= myEventHandler;
		}
	
		static void myHandler/Delegate	(Object sender, eventGenerator args){
		//do something with the generator properties/args
		}

FILES STREAMS
- The Stream class defines four bool properties named CanRead, CanWrite, CanSeek, and CanTimeout. 
- Use the BeginRead, EndRead, BeginWrite, and EndWrite 
methods to read or write the stream asynchronously

Filestream.- Used for streams of bytes only. Can be created with different arguments such as FileMode(open,append,truncate), FileAccess(read,write), FileShare(none,read,write)


StreamWriter.- text filename, bool append(`true` if you don't want to delete the file), encoding(Default,Unicode,ASCII) and int size;  
StreamReader.- string filename or Stream, encoding(default encoding), bool detect(will try to detect encoding) and int size

FILES

- Set the directory for the program
	Environment.CurrentDirectory = "D:\\"; 
- Set the path for the file. Paths are handled as strings an can be concatenated
- these classes assist to listing files and folders in a directory. The Static File and Directory classes return arrays of strings when requiring single pieces of information. Meanwhile the Instance DirectoryInfo and FileInfo return arrays of objects when requiring multiple pieces of information)

File has also methods for reading and writing bytes, text or lines with optional encoding arguments

	string[] strLines = File.ReadAllLines(strPathName); 
	File.WriteAllText(strPathname, strFileText); 

- When calling for DirectoryInfo and unless you want to call the Refresh method to update the Exists variable, then use CreateSubdirectory first. 
- Bitwise operations are performed to find the Attributes of a DirectoryInfo object

	//Creating a stream to a file with different levels of access
	 FileStream fstream = fileInfoObj.Open(mode, access, share); 
 
> Creating immutable strings can be much slower when dealing with multiple strings. StringBuilder and StringWriter offer solutions where the string can be manipulated or recreated each time

Generics and Constraints
When creating a method instead of the regular type sue <T> (Same as java) to be able to specify any type(almost) when calling the method.
> I mean almost because the operations that the method perform(ex. subtraction) must already be defined

**Constrains.-** Can apply to Generics in order to limit the input types (because of the supported method operations)

	//limit to struct type
	class Point<T> where T: struct;

	//limit to  class with parameterless constructor
	class Point<T> where T: class, new() 

	//limit to basic types using an interface (ex. convertible toDouble())
	//(strings also implement Iconvertible)
	class Point<T> where T:IConvertible 

	 // Generic Parameterless Constructor will set values to 0 
	// and references to null
    public Point() { 
        X = default(T); 
        Y = default(T); 

System.Collections.Generic superseded the System.Collections and it comes with generic versions of Queue, Stack, Dictionary, SortedList, and List (which is the generic version of ArrayList) 

Nullable.- a value type that is associated with a bool to indicates whether the value is present or not.  

A class can have a few fields among those an integer to which this 3 states can apply:
		initialized int = anynumber; 	//1
		notInitialized = 0;				//2
		// notPresent = not applicable = nullable(null)	//3

Null is not normally applicable to primitive data types(value types) such as int and boolean, but for ex. IsChecked property of the CheckBox control can be true, false, or null.

	//being DateTime a Structure this is valid anyways
	Nullable<DateTime> ndt = null; // or sintax DateTime? ndt;
	
	//needsexplicit casting when assigning bool b = (bool)nb
	if((bool)nullableBool){			

	//assign default date if null
	DateTime dt = ndt ?? new DateTime(2007, 1, 1); 
page 214