#### GENERICS AND CONSTRAINS

When creating a method instead of the regular type use `<T>` (Same as java) to be able to specify almost any type when calling the method. Almost because the operations that the method perform(ex. subtraction) must already be defined

**Constrains.-** Can apply to Generics in order to limit the input types (because of limited support for operation methods)

		//limit to struct type
		class Point<T> where T: struct;

		//limit to  class with parameterless constructor
		class Point<T> where T: class, new() 

		//limit to basic types using an interface (ex. convertible toDouble())
		//(strings also implement Iconvertible)
		class Point<T> where T:IConvertible 

	 	// Generic Parameterless Constructor will set values to 0 
		// and references to null
    	public Point(){ 
        	X = default(T); 
	        Y = default(T); 

Windows comes with predefined libraries that let you create quick collections. `System.Collections.Generic` superseded the `System.Collections`(for creating your own) and it comes with generic versions of Queue, Stack, Dictionary, SortedList, and List (which is the generic version of ArrayList) 

**Nullable.-** a value type that is associated with a bool to indicate whether the value is present or not.  

A class can have a few fields among those an integer to which this 3 states can apply:
		initialized int = anynumber; 	//1
		notInitialized = 0;				//2
		// notPresent = not applicable = nullable(null)	//3

`null` is not normally applicable to primitive data types(value types) such as int and `boolean`, but for ex. `IsChecked` property of the CheckBox control can be `true`, `false`, or `null`.

	//being DateTime a Structure this is valid anyways
	Nullable<DateTime> ndt = null; // or sintax DateTime? ndt;
	
	//needsexplicit casting when assigning bool b = (bool)nb
	if((bool)nullableBool){			

	//assign default date if null
	DateTime dt = ndt ?? new DateTime(2007, 1, 1); 
