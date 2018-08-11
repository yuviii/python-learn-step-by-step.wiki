**Exception Handling in Python**

Errors in the code are the most frequent problem faced by the programmer during the runtime. However the errors cannot be ignored or cannot be totally prevented as it depends upon the procedure of the execution, data types and are always unpredictable.

> "Errors comes to make you perfect programmer"

Basic Syntax of Error handling

    try:
    	statement
    except errorType:
    	statement
    else:
    	statement here if code execute successfully
    finally:
    	statement here always run 

**Explanation**

Programme execute block of code inside the try statement. If any errors raised then the control will be passed to except. However it will check the raised error against the error type. If the error raised is matched then the code inside the except is executed.

The else is executed only after the success full try attempt. However finally is always safer way in the error handling. Finally is executed every time.

Example 

    try:
    	raise ZeroDivisionError
    except ZeroDivisionError:
    	print("TypeError, please made the input value to integer")
    
    else:
    	# if try is success 
    	# this section runs
    	print("I am in else")
    
    finally:
    	#  this runs everytime
    	print("I am in finally")




for more [Read in detail about Error handling examples and customs Exception click here (https://aitoml.com)](https://aitoml.com/python/exception-handling-in-python-with-details-and-example/)