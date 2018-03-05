3/5/2018 9:21:49 AM 

**Delegates**.- Delegates are, conceptually, function templates; that is, they express a contract a function must adhere to in order to be considered of the "type" of the delegate.

They can be used to associate objects and methods at runtime

		delegate void GradeDelegate();

		class Student 
		{
			public void A() { Console.WriteLine(name + " got an A"); }
			public void B() { Console.WriteLine(name + " got a B"); }
			public void C() { Console.WriteLine(name + " got a C"); }
			static public GradeDelegate Grade;
			public string name;
			public Student(string n) { name = n; }
		}
		class TestClass {
			static void Main()
			{
				Student[] stds = new Student[2];
				stds[0] = new Student("Bob");
				Student.Grade += stds[0].B;
				stds[1] = new Student("Mary");
				Student.Grade += stds[1].A;
		
				Student.Grade();
				//displays both students’ grade functions:“Bob got a B”
				//“Mary got 
			}
		}

____

#### Databases

**Information Schema**.- Tables that contain information about other tables, such as data ranges, types, constrains
	
	String connectionString =
    	"Data Source=(local)\\SQLEXPRESS;Initial Catalog=Checkbook;Integrated Security=True";

	using (SqlConnection conn = new SqlConnection(connectionString))
		SqlCommand cmd = new SqlCommand("...")
		try{
     		conn.Open();
      		SqlDataReader reader = cmd.ExecuteReader();//(ex. select)
				//or Scalar(ex. sum), NonQuery(ex. create)
			while(reader.Read()){... // arrows or
					reader[index]
					reader["column"]
					reader.GetValue(index)
					reader.GetString(index)

>stored procedure is a set of pre-compiled SQL code stored in a database and executed as a script

____

2/7/2018 8:08:17 PM 

#### Binding
- Done through properties (turn your fields into properties)
- Properties from your main class send a string(`event`). If you have a collection list you can pass on the event by extending to  `ObservableCollection<myClass>` instead of just List<myClass>

**Binding source.-** The class whose properties broadcast events, is extended by `INotifyPropertyChanged`
	
	public event PropertyChangedEventHandler PropertyChanged;
	public void NotifyChanged(String property) 
        {
            if (PropertyChanged != null) //if anybody is listening
                PropertyChanged.Invoke(this, new PropertyChangedEventArgs(property));

**Bound Control**.- Listens to events. The xaml page and the controls register with the source
  	
	//Advantage of second style is that a window will popup so you can select within the project properties
	Text="{Binding ElementName=Checkbook, Path=SelectedTransaction.Amount, StringFormat=C}""
 	Text="{Binding ElementName=Checkbook, Path=SelectedTransaction.AmountString}"

**Interfaces:**
- All methods are abstract
- Classes can inherit from a single class, but they can support functionality from multiple interfaces.

____
![](gui)
1/31/2018 8:41:01 PM 

>If you have several controls for an area, always put them inside a grid control. It's better for moving, aligning and applying styles to controls


1/24/2018 6:34:41 PM 

>xaml called samel like camell with an s


1/10/2018 7:17:19 PM 

Verbatim.- strings with @, what are they used for?
Regex101.com to test your regex live
	//Captures
	Groups[0] = "Bob Smith" // the entire match string
	Groups[1] = "Bob"
	Groups[2] = "Smith"



_____
.	


12/6/2017 6:59:56 PM 
>Keyword `internal` instead of public, means public only to the project/assembly
	
11/30/2017 10:19:22 AM 
#### REGEX

Appears to be used with string arrays. 
A string "\\d{3}-\\d{3}-\\d{3}" or @"\d{3}-\d{3}-\d{3}" looks for this format 111-222-333 in a long paragraph string
@"^\d{3}-\d{3}-\d{3}$" delimits the string a would ignore this for ex. a111-222-333X

- ^ or & delimiters, c# can set it to by file or by line
- . any char but new line 
- \w alphanumeric characters
- \b first or last char in a word
- \d digits
- \s space
- ? one or more times
- + at least one time
- * any number of times
- {} repeat ex.{3,} at least 3 times
- [] ranges or alternatives ex.[0-9][ab][^xy] is any except
- () groups
- \1, \k<MyGroup> use the previous group match. Declare group(?<MyGroup>...)
- (?#Comments) 
- x(?=y) (ignore sufix) find xy but don't include y in search results
- (?<=y)x find match but ignore writing prefix in the results



_____
.	

				11/24/2017 7:27:19 PM

>Context.- Give me more information behind this operation or object. 
>Sort vs OrderBy.- While sort changes the original list, OrderBy returns an IOrderedEnumerable<T> (I think OrderBy is also referred as stable sort) 

**ToolStripMenuItem**
&& Sets the underline Alt key
- Creates a divider

>For opening a second form in modal (preventing the origin form to be modified) use `newForm.ShowDialog()` instead of just `newForm.Show()`

**StringBuilder**

Used when many string concatenations are needed. (Is just a couple concatenations are needed might as well use String.Concat, String.Join or +=)

- **Capacity.-** sets the total guaranteed number of characters
- **Length.-** sets the number of readable chars, the rest of chars will be set to null chars `\0` up to the set capacity of the StringBuilder
   

_____
.	
			11/21/2017 8:47:49 PM 

The `Using ` keyword can be used as a directive (at the beginning of a class), or can also be used as an statement

				using (Font font1 = new Font("Arial", 10.0f)) 
				{    byte charset = font1.GdiCharSet;	}
 
				//equals
  				Font font1 = new Font("Arial", 10.0f);
  				try
  				{    byte charset = font1.GdiCharSet;  }
  				finally
  				{    if (font1 != null)
      				((IDisposable)font1).Dispose(); } }

>When the lifetime of an IDisposable object is limited to a single method, you should declare and instantiate it in a using statement. 
_____
.	

11/16/2017 10:50:31 AM

**GUI**

**ListBox**

Items in the list are added through code and can be referenced by indices. An array of objects can be added (`addRange()`) using the avail object's toString method

- MultiColumn.- The whole list in one box, or add scrollbars
- SelectedIndex or Indices.- single or collection of indices
- SelectedItem or Items.- single or collection of references
- SelectionMode MultiExtended.- Extended allows a combination of selections with keyboard and mouse

**ListView**

Has options for icons, checkboxes, file details, in different columns. Small or large images list is contained in the ImageList array  

- Activation.- One or double click
- View.- switch between, large/small icon/ item details
- ItemActivate .- Event that uses the SelectedItems or Indices property of any clicked items 

**TabControl**
Controls are added to TabPages, TabPages are added to TabControls.

TabPage.- Similar to Panels and GroupBoxes
TabPages.- Apparently one tab control can have several tab pages??
SelectedTab.- The TabPage, but only 1 can be seen at a time??
SelectedIndexChanged.- event about which TabPages 


page 478.
_____
.	

11/15/2017 6:04:59 PM

#### CLASS 06
 **Indexer property.-** Allow to get and set object from a class or collection, using array notation. Appear to be mostly used with collections  

				class Program{
        			static void Main(string[] args){
            			test tstobj = new test();
            			tstobj.b = 0;
            			tstobj[0] = 234;
            			tstobj[1] = 456;}}
    			class test{
        			int i;
        			public int b;
			
        			public int number
						{set { i = value; }}
        			public int this[int index]
						{ set{i = value;} }

**Debugging**
Step into = next step
Step over = jump step
Step out = previous step
From debug windows:
- Use Watch to follow a value 
- Use Immendiate to inject and test values 

**GUI**
naming controls.- start the name with the control name ex.button so if you type button you will find all your buttons
The events' `sender` object can be sort of casted to different control events 
		void myEvent(object sender, EventArgs e){
			if(sender as Button == anyOfMyControls){ //otherwise b==null
_____
.		

11/10/2017 9:10:46 PM

#### Class 06
 
**Delegate.-** Type safe function pointer. Enforcing a method signature and behaviour. 

		//Creating your method(button1_Click) that points to EventHandler
		//this goes under designer.cs
		this.button1.Click += new System.EventHandler(this.button1_Click);
		//Define what your delegate will do under Form.cs for ex.
		 private void button1_Click(object sender, EventArgs e){
- **Event Handler.-** Can handle events from multiple senders
- **Controls.-** Visual Objects that send events
- **Forecolor.-** A property that usually determines the color of the text
- **Anchoring.-** fixed distance from sides of a container
- **Docking.-** variable size, fills an specified portion of the container 
- **Padding.-** Distance from the edges of the container. A control can be a -container ex. button contains text label
- **Minimum and Maximum Size.-** Control how much the user can manipulate the size of the container
- **Caption.-** Brief text description
- **GroupBoxes vs Panels.-** groupboxes have caption but no scrollbars and panels have scrollbars but no caption. 
Behaviour/SizeMode.- image properties

_____
.

11/8/2017 6:20:06 PM

**extension methods**.- static methods that access an obj to modify data??  
shallow(returning a reference) vs deep(returning another object) copy
while coding fields should be accessed through properties

**VS Studio**
- From the project Properties/debug we can specify the command line arguments for a console application. Instead of having to do it from actual cmd
- Right click on references/add (project explorer) to add a reference to another project and be able to use its code.
_____
.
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
> 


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

**Attributes.-** supplies a message/warning to users of the code, informational string lines with parameters. Will show to whoever hovers over the method (underlined in green)

- static properties or methods only access static fields
>

	//in class car if using a static get for a static sn
	//then you can say
	Car.SerialNumber
	//instead of  
	Maverick.SerialNumber
	Pinto.SerialNumber
	//sn is the same field accross objects


>It is easier to modify an structured piece of software than a balloon of efficient code 

>Infinite loop also called pace maker

Sort of like pointers
out only writes to the value (most used) video from 830 to 900
ref reads and writes?
_____
.
			
10/18/2017 6:15:00 PM 

- A property doesn't need to have a backing field. 
		public int R { //calculated using private fields x,y }

- Keyword with capital `String` makes use of the .NET file system. Otherwise, should make no difference to use either up or lowercase keyword. 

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
- In VS the object browser shows the list of assemblies which also contain namespaces

> retype the curly bracket at the end of a class or namespace to reformat the current section
> vs runs on default debug mode, could be changed to release
> Ctrl+space brings the intellisense window back when typing code

#### Environment and Project Structure
 
-  References are part of the project setup and they point to assemblies at link time. 
-  Assemblies are group of provided classes and methods ex.`system`, sort of like a library
-  namespace is an association of classes

`Namespaces` are an organization tool and they can be embedded inside other namespaces within the same cs file

		//It's just an organization tool 
		namespace myfirstNS.mySecondNS { }
		//same as
		namespace myfirstNS{
					mySecondNS { }

This doesn't mean that all classes inside mySecondNS are also inside myFirstNS. The dot in `myfirstNS.mySecondNS` is just a naming convention. Assemblies follow the same naming convention

