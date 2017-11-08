**Lambda Expressions**
		// These 2 are equivalent expressions:
		var queryInKeywords =
                from number in numbers
                where number < 9
                select number;

        var queryInLambda = numbers.Where(number => number < 9);

**Exceptions**

- Have To be caught from more specific (ex. catch(System.Argument){}) into more general (ex. just catch{}//anything)
- Finally always gets executed. It is the common denominator that get's executed after `try` or any of the `catch` clauses
- You can catch system exceptions or you can `throw` your own (which are again either based on system exceptions or some exception created by you) 
- A custom exception class will extend one of the base extension classes. It contains one or more constructors that can add output information 

	//this is my own exception class
	public class VendBadFlavorException : Exception{
        public VendBadFlavorException(string msg2)
            : base(string.Format("MESSAGE1 {0}", msg2)){ }
    
	//when calling from another class, create exception object
	 throw new VendBadFlavorException(string.Format(
                "{0} MESSAGE2", moreInfoObj ));

	//from a 3rd class, the handle will print 2 msgs concatenated
	try {... } catch(VendBadFlavorException s) { Print s }

_____
.

Attributes.- supplies a message/warning to users of the code, informational string lines with parameters. Will show to whoever hovers over the method (now underlined in green because of the attribute)

- static properties or methods only access static fields

	//in class car if using a static get for a static sn
	//then you can say
	Car.SerialNumber
	//instead of  
	Maverick.SerialNumber
	Pinto.SerialNumber
	//sn is the same field accross objects
Assignment notes:
- it wasn't necessary to have to price fields on purchase price. One only (ex. decimal)
- for the coin class Move the enum to inside the class brackets   

structure is the opposite of efficiency ???
It is easier to modify an structured piece of software than a balloon of efficient code 

infinite loop also called pace maker

Sort of like pointers
out only writes to the value (most used) video from 830 to 900
ref reads and writes?
_____
.
			
			10/18/2017 6:15:00 PM 

- A property doesn't need to have a backing field. 
		public int R { //calculated using private fields x,y }

- Should make no difference to use either but lowercase keyword should be more protable if hypothetically the code is to run on a VM compiler outside of windows(because it doesn't have access to the installed .net???)
		String y // class inside the .net framework
		string y // type, keyword within the language

Dry code = don't repeat your self 

#### Enumerations
			enum color (black, white)
			
			//need to use this before the parse to check 
			//for possibility of converssion
			if(Enum.isDefined(typeof(Color),input))

			//attempt to obtain an enum value from input
			color.paint = (color)Enum.Parse(typeof(color),input)


decimal money 100.33M; //stands for money, not really but easy to remember
Console.WriteLine($"{money:C}"); /// C stands for currency format specifier
_____
.

			10/11/2017 6:11:05 PM
 
#### Compiler

- When there are multiple projects in a solution, they will all attempt to compile at the same time. This can be disabled from Solution Properties / Config properties

Add namespace System.Diagnostics then you can call Debug.Writeline(String, input0, input1) to send msgs to the debug output
	
		//Not sure what the third param is here for yet
		Debug.Writeline("Report this {0}", 123, 0)
		//Prints:
		//Report this 123

#### Methods vs Fields vs Properties

- object actions can be defined as methods while states can be fields, properties are hybrids of methods and fields
- Properties can also be called controlled fields
- The symbol for methods is a cube, for fields is a prism and for properties is a wrench, this can be seen from the object browser
- Although `private` access modifier is default in c#, it is good practice to specify it specially when working with multiple languages

		public int Odometer{ //property
			get{ 
				return MilesDriven; }
		
			//property is public but only methods from
			//current class will be able to use set{}
			private set {
						//if value we are asigning is higher: proceed! 
						if (milesdriven <value){
							milesdriven = value; 

>auto implemented properties(a property with undefined setter and getter) are hard to test for errors???
>ctor = constructor abbreviation
__________
.


		10/04/2017 10:03:39 AM 

#### CMD

- Vs has it's own cmd for compiling apps. Called "Developer command prompt" can use tab to navigate through directories 
- When a compiled file is executable means is linked to a compilation of objects. You can also compile into individual objects/files (webapps??)


#### Compiler

- Solutions contain projects, each project can have it's own main method.
- Projects can belong to different solutions 
- Each Solution has it's own start-up project, and we need to specify which you want to run otherwise defaults to 1st project
- In VS the object browser shows the list of assemblies which contain namespaces

> retype the curly bracket at the end of a class or namespace to reformat the current section
> vs runs on default debug mode, could be changed to release
> Ctrl+space brings the intellisense window back when typing code

#### Environment and Project Structure
 
-  References are part of the project setup and they point to assemblies at link time. 
-  Assemblies are group of provided classes and methods ex.system, sort of like a library
-  namespace is an association of classes

`Namespaces` are an organization tool and they can be embedded inside other namespaces within the same cs file

		//It's just an organization tool 
		namespace myfirstNS.mySecondNS { }
		//same as
		namespace myfirstNS{
					mySecondNS { }

This doesn't mean that all classes inside mySecondNS are also inside myFirstNS. The dot in `myfirstNS.mySecondNS` is just a naming convention. Assemblies follow the same naming convention
