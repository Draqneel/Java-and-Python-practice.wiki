**Default all classes in java extends from `Object` class**  
If we create new object: `Object newObject = new Object();`  
'newObject' - not appear object, it is just a link.  
___
When link equals `null` it targeting by Garbage Collector,   
it means that GC will destroy that link soon.
___  
We can try call GC by command `System.gc()` but there is no guarantee that this will work.  
All objects have a method `finallize()` it will be called when GC will clean.   
___   
Also we can work with `Runtime` class (creating by Runtime.getRuntime() static method),  
and use methods `freeMemory()` or `totalMemory()` we can compare two values of memory. 
 
