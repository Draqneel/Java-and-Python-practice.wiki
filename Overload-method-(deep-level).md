# Which metod will be called first?  
Project:  https://github.com/Draqneel/Java-and-Python-practice/blob/master/OverloadMethodsExample/src/ru/ivmiit/Main.java
    
If input value is primitive Java getting borders of data type   
and called method as close as possible of input value (too primitive)  
but values with floating point will be last  
`short -> int -> long -> double`  
then Java use autoboxing (casting to wrapper class)  
`short -> int -> long -> double -> Short`  
another autoboxing (Short -> Object)  
`short -> int -> long -> double -> Short -> Object`  
in the end will be casted to array classes (but it must be alone).

Final: `short -> int -> long -> double -> Short -> Object -> Short... || short... || Object ...`
