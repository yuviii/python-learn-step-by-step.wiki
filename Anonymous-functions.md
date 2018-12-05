

**Lambda Functions**

Lambda functions are one line functions that return the function object. It takes the single statement. These are the shorthand code.

Declaration of the lambda function

	   lambda arguments: statement

> It starts from the lambda keyword. lambda arguments are the arguments passed in the lambda function and statement is the expression or task performed.

Basic example of the lambda function

    prod = lambda x,y : x*y
    print(prod(3,5))

output 
15

**Map Functions**

Map function expects one argument as the function and other one iterable element like list or dictionary

Example of Map

    prod = map(lambda x:x*2,[1,3,4,5])
	print(list(prod))

Output
[2,6,8,10]

> **Explanation**
> In the above example the lambda function applies to the iteration and does the multiplication with 2 on each iteration. This returns the map object

Map with Dictionaries using lambda function

    data = [{'name':'yubaraj', 'address':'itahari', 'course':'python'},
    		{'name':'hari', 'address':'kathmandu', 'course':'android'},
    		{'name':'shyam', 'address':'pokhara', 'course':'java'},
    		{'name':'raju', 'address':'pokhara', 'course':'python'}]
    
    allName = list(map(lambda x:x['name'], data))
    print(allName)

Output
> ['yubaraj', 'hari', 'shyam', 'raju']

**Filter Functions**

Filter function expects the two arguments, one is function and another is iterable argument. The function applied to each element of the iterable data and return true or false.

Basic declaration

    filter(arguments_function, iterable_arguments)

Example
	

    data = [{'name':'yubaraj', 'address':'itahari', 'course':'python'},
    		{'name':'hari', 'address':'kathmandu', 'course':'android'},
    		{'name':'shyam', 'address':'pokhara', 'course':'java'},
    		{'name':'raju', 'address':'pokhara', 'course':'python'}]
    
    allName = list(filter(lambda x:x['address']=='pokhara', data))
    print(allName)

OutPut
> [{'name': 'shyam', 'address': 'pokhara', 'course': 'java'}, {'name': 'raju', 'address': 'pokhara', 'course': 'python'}]

Assignments


Given 
  
        a = ['Hari', 'Shyam', 'rAm', 'Sharmila', 'SITA']


1. Convert the items of the list a to lowercase using map function.
2. show the items from the list having 4 character length.
3. create the lambda function that shows the length of the list.


for more [Read the remaining all chapters in detail  click here (https://aitoml.com)](https://aitoml.com/)


