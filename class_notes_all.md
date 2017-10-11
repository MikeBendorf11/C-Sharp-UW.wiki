__________

	10/04/2017 10:03:39 AM 

### CMD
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
