
#### OPERATORS

- 0perator overloading is much more common in structures than 
in classes, because structures deal more with numeric types
- At least one of the parameters must be the same type as the class. For this reason, you don't need the `new` modifier when declaring an operator that‘s already declared in an ancestral class
- Operators are never declared as virtual
- `op_Subtraction` is the name that you‘ll see in the .NET Framework class library documentation for classes and structures that define their own operators (ex. System.Decimal)
- Apart from defining operator methods (+,-,<,>,etc) it is also recommended to create methods with standard names (Add, Subtract, Multiply and Divide); so they can be used by scripting languages. Operator can either be defined in terms of the Standard name or the operator symbol

			public static int operator - (SuperDate sdLeft, SuperDate sdRight){ 
				return sdLeft.CommonEraDay - sdRight.CommonEraDay; 

			public static int Subtract(SuperDate sdLeft, SuperDate sdRight){ 
    			return sdLeft.CommonEraDay - sdRight.CommonEraDay; 

`GetHashCode` According to the Equals method; two objects that are equal must return the same integer from GetHashCode.

`implicit` `explicit` used for casting and conversions  

`partial` keyword used before declaring a class to allow the class completed among different files. An alternative to inheritance. 

**Interfaces.-** Are classes with method declarations that other classes will have to define. 

- A class can derive from only one other class, but a class (or structure) can implement multiple interfaces, which must be separated by commas. 
- All interfaces begin with a capital letter

	class SuperDate: ExtendedDate, IComparable 

#### EVENTS

	static void Main(){
		//create instance of handler/delegate then
		eventGenerator.sendEvents
		
		//register the handler/delegate with the event
		//this option calls for method myHandler bellow
		eventGenerator.typeOfEvent += myHandler;
				
		//but could also do it using the delegate keyword (anonymous class)
		//and then ignore the the static method bellow
		//eventGenerator.typeOfEvent += delegate{
		//do something with the generator properties/args} 

		//stop listening for events(recommended)
		eventDelegate.typeOfEvent -= myEventHandler;
		}
	
		static void myHandler/Delegate	(Object sender, eventGenerator args){
		//do something with the generator properties/args
		}
	}

#### STREAMS

- The Stream class defines four bool properties named CanRead, CanWrite, CanSeek, and CanTimeout
- Use the BeginRead, EndRead, BeginWrite, and EndWrite methods to read or write the stream asynchronously

**Filestream.-** Used for streams of bytes only. Can be created with different arguments such as FileMode(open,append,truncate), FileAccess(read,write), FileShare(none,read,write)

		new FileStream(strFileName, FileMode.Append, FileAccess.Write)
	
		//Creating a stream to a file with different levels of access
	 	FileStream fstream = fileInfoObj.Open(mode, access, share);  

**StreamWriter.-** string filename, bool append(true if you don't want to delete the file), encoding(Default,Unicode,ASCII) and int size;  
	
	//any of these arguments from left to right
	new StreamWriter(string filename, bool append, Encoding enc, int size)

**StreamReader.-** string filename or Stream, encoding(default encoding), bool detect(will try to detect encoding) and int size

#### FILES

- Set the directory for the program
	Environment.CurrentDirectory = "D:\\"; 
- File Paths are handled as strings an can be concatenated
- The Static File and Directory classes return arrays of strings(list of files or directories) 

File has also methods for reading and writing bytes, text or lines with optional encoding arguments

	string[] strLines = File.ReadAllLines(strPathName); 
	File.WriteAllText(strPathname, strFileText); 

- Files and folders don't have to exist when creating FileInfo or DirectoryInfo objects

When calling for `DirectoryInfo` and unless you want to call the Refresh method to update the Exists variable, then use `CreateSubdirectory` method first.
	
	DirectoryInfo subdir = dirinfo.CreateSubdirectory(strSubPath);
 
Bitwise operations are performed to find the `Attributes` of a DirectoryInfo object
		//non-zero if dirInfo is a valid DirectoryInfo object
		dirinfo.Attributes & FileAttributes.Directory; 
