
> Functions is group of statement that are purposed to perform the specific task
> Basically function are used in programming to organize the code and make it reusable whenever necessary. 

Basically there are two types of functions

 1. User defined function
 2. Built in function
 
 > User defined function are the function made by the programmer and built in function are the function shipped with the programming language.

**Function declaration**

    def function_name(parameters):
		"""docstring"""
		statement(s)

Function example to add two number

    def add(a, b):
	    '''
	    this function add the two numbers provided
	    '''
	    sum = a + b
	    print(sum)
	
	add(5,6)
output is 11

**DocString**

Python documentation strings (or docstrings) provide a convenient way of
associating documentation with Python modules, functions, classes, and methods. 

An object's docsting is defined by including a string constant as the first
statement in the object's definition. 

It's specified in source code that is used, like a comment, to document a
specific segment of code.

Example
 

    print(add.__doc__)

**The return statement**

Return statement return the value to the calling function. Unlike other programming language it is not necessary to define the return type in the function

     def add(a, b):
	    '''
	    this function add the two numbers provided
	    '''
	    sum = a + b
		return sum
	
	print(add(5,6))

**Default argument functions**

The function where arguments are provided with the default values

     def add(a, b=10):
	    '''
	    this function add the two numbers provided
	    '''
	    sum = a + b
		return sum
	
	print(add(5))

Here the output is 15. It will take the default value of b as 10.

**Variable Length arguments**

    def functionname([formal_args,] *var_args_tuple ):
       "function_docstring"
       function_suite
       return [expression]
      
\* is put infront of the argument name , this hold the any number of the tuple

example

    #!/usr/bin/python
    def printNumber( arg1, *varNumber ):
       "This prints a variable passed arguments"
       print ("Output is: ")
       print (arg1)
       for var in varNumber:
          print (var)
       return;
    
    printNumber( 10 )
    printNumber( 70, 60, 50 )


for more [Read the remaining all chapters in detail  click here (https://aitoml.com)](https://aitoml.com/)
