Method is thing where you write your program algorithm. Algorithm consists of commands. Every command (excluding if-else and loops) must end with semicolon ';'. Some code structures are described here.
# Variable
Variable is a container where you can store something. To create variable you can use such structure:
```
type name;
```
where type is type of variable, and name if name of variable.
You can also put a value into variable when creating it. To do it you can use such structure:
```
type name = value;
```
where type is type of variable, name if name of variable, and value is what you want to put in variable.
You can put value in variable after creating it in other command using such structure:
name = value
where name if name of variable, and value is what you want to put in variable. See specific wiki page for details.
# Method call
You can call any method. It will cause that your current method pauses, called method executes, and your current method resumes. You must pass argument in called function if that function needs them. To call function use such structure:
```
functionName(argValue1, argValue2...)
```
where functionName is name of function that you want to call, argValue1 is value passed to first argument, argValue2 is value passed to second argument and so on. Function can return value that can be used in your code. To use it just put function call as value where you want.
# 'new' expression
Object of class is value of this class type. You can create object of class using 'new' expression. 'new' keyword calls the constructor of class, passes arguments to constructor, and returns object of class. To use 'new' use such structure:
```
new className(argValue1, argValue2 ...)
```
where className is name of class of object you want to create, argValue1 is value passed to first argument, argValue2 is value passed to second argument and so on.  To use object as value just put 'new' expression as value where you want.
# Return
As you already know function can return value. To return value from function you should write 'return' statement in function. This statement returns value you give, and stops function execution. 'return' statement should look like this:
```
return value;
```
where value is the value that you want to return from function.
# If-else
# Loops