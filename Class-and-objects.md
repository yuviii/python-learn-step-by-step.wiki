**Classes**

	> Class in python are the basic building of creating the attributes and properties together. Here attributes refer to the variables and properties refers to the method.
	> The function defined inside the class are called methods

Class Declaration in python

    class ClassName:
	    variable_name
	    def methodName(self):
		    statement

> Class Name always starts with Uppercase whereas method name starts with the lower case

Simple Example of class

    class Person:
    	name = "Manita"
    	course = "Python"
    
    	def getName(self):
    		return self.name
    	def getCourse(self):
    		return self.course
    
    
    student = Person()
    print(student.getName())
    print(student.getCourse())

**Output**

 Manita

 Python

> **Explanation**

> Here the class keyword represents the creating the class. By default empty constructor is created. There is two string type variable and two getters. Self passed in the function has basically no purpose, Its the conventions. Here student is object and from one class multiple objects can be created and are different from each other

for more [Read in detail about class and inheritance click here (https://aitoml.com)](https://aitoml.com/python/class-in-python-with-detail-example-and-explanation/)