### We have selected PEP8 as the coding standard for our codes. 

This is a convenient one as we saw many benefits of it. PEP 8 generally helps to make code more consistent when working on projects with other developers. There is a command-line program, pycodestyle (previously known as pep8), that can check our code for conformance. Another reason to stick to PEP8 is to make collaboration on the project easier. One obvious benefit is that it will enforce the same standards for all the developers. But there’s more: if some of the team members stick to pep8, they have their editors configured for an automatic compliance check. So every time they open your code, they’ll see warnings everywhere, which is really annoying.


### Naming Conventions: 

*Function naming: Use Lowercase word or words. Separate words by underscores which improve readability. As an example: def function(): , def my_function():

*Variable naming: Use a lowercase single letter, word, or words. Separate words with underscores to improve readability. As an example: x , var, my_variable.

*Class naming: Start each word with a capital letter. Do not separate words with underscores. This style is called "PascleCase". Example: Model, MyClass.

*Method naming: Use a lowercase word or words. Separate words with underscores to improve readability. Example: class_method, method.

*Constant naming: Use an uppercase single letter, word, or words. Separate words with underscores to improve readability. Example: CONSTANT, MY_CONSTANT, MY_LONG_CONSTANT.

*Module: Use a short, lowercase word or words. Separate words with underscores to improve readability. Example: module.py, my_module.py

*Package: Use a short, lowercase word or words. Do not separate words with underscores. Example: package, mypackage.

 
### File and folder Naming :
 
*The source file has the extension (.py)
 
*The Name of the file character should be limited. We decide it will be less 
 than 50 (<50)


### Maximum Line Length and Line Breaking:

PEP 8 suggests lines should be limited to 79 characters. This is because it allows you to have multiple files open next to one another, while also avoiding line-wrapping.

Python will assume line continuation if code is contained within parentheses, brackets, or braces.

Example: 

def function(arg_one, arg_two,
 
             arg_three, arg_four):
 
   return arg_one
 
If line breaking needs to occur around binary operators, like + and *, it should occur before the operator. This rule stems from mathematics. Mathematicians agree that breaking before binary operators improve readability.

Below is an example of breaking before a binary operator:

*Recommended

total = (first_variable

         + second_variable

         - third_variable)

You can immediately see which variable is being added or subtracted, as the operator is right next to the variable being operated on.

Below is an example of breaking after a binary operator:

*Not Recommended

total = (first_variable +

         second_variable -

         third_variable)


### Formatting and Indentation: 
 
 * The nested block will be properly indented like 1 tab from the method.
 
 * After finishing the statement, there will be two line gaps.

Consider the following example:

x = 3

if x > 5:

    print('x is larger than 5')

The indented print statement lets Python know that it should only be executed if the if statement returns True. 


### Whitespace:

On whitespaces, just avoid being too extra in using them. Like for example when assigning value to a variable, 1 space is enough before and after the equal sign. Don't use more than 1 space before and after the equal sign.

Example:

z = x + y

Another one is in function call parameters.

Do it like this:

sum(x, y)

Don't do it like this:

sum( x , y )


### Return Statement: 

Be consistent in return statements. Either all return statements in a function should return an expression, or none of them should. If any return statement returns an expression, any return statements where no value is returned should explicitly state this as return None, and an explicit return statement should be present at the end of the function (if reachable):

** Correct:**

def foo(x):

    if x >= 0:

        return math.sqrt(x)

    else:

        return None

def bar(x):

    if x < 0:

        return None

    return math.sqrt(x)

** Wrong:**

def foo(x):
   
 if x >= 0:
   
     return math.sqrt(x)

def bar(x):

    if x < 0:

        return

    return math.sqrt(x)


### Exception Handling:

The try and except block in Python are used to catch and handle exceptions. Sometimes we may find errors in any of the sections. To solve it we have to need a plan for the possible exception and make some mechanism to solve the exception automatically.


### Block Comments:

PEP 8 provides the following rules for writing block comments:

* Indent block comments to the same level as the code they describe.

* Start each line with a # followed by a single space.

* Separate paragraphs by a line containing a single 

Here is a block comment explaining the function of a for a loop. Note that the sentence wraps to a new line to preserve the 79 character line limit:

for i in range(0, 10):

    # Loop over i ten times and print out the value of i, followed by a

    # new line character

    print(i, '\n')


### When to Avoid Adding White space:

Too much white space can make code overly sparse and difficult to follow. PEP 8 outlines very clear examples where white space is inappropriate.

The most important place to avoid adding white space is at the end of a line. This is known as trailing white space. It is invisible and can produce errors that are difficult to trace.

The following list outlines some cases where you should avoid adding white space:

Immediately inside parentheses, brackets, or braces:

Recommended:
my_list = [1, 2, 3]

Not recommended:
my_list = [ 1, 2, 3, ]

And also some other cases too.


### When to Ignore PEP 8:

The short answer to this question is never. However, some guidelines in PEP 8 are inconvenient in the following instances:

*  If complying with PEP 8 would break compatibility with existing software.

*  If code surrounding what you’re working on is inconsistent with PEP 8.

*  If code needs to remain compatible with older versions of Python

