# Abstract classes  
This type of classes have **abstract** keyword, it means that **we can't create object of this class**, but we can create a link.  
Example: `MyAbstract abstract;` - **right**  
         `MyAbstract abstract = new MyAbstract;` - **wrong**   
Abstract classes serve for creating abstractions (*thanks, cap*) - objects being parents for other objects, but we don't need specific realisation.  
For example:  
Parent: `Figure (abstract)`  
`Rectangle, Circle, Square (childs)`
# Abstract methods
If class have one or more abstract methods it **must** be abstract.  
Abstract methods **must** be override in childs (abstract methods have **abstract** keyword too).  
# Final classes and methods  
**Final class** - can't be extended.  
**Final method** - can't be overrided.  