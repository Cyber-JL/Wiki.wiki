## Creating Python Classes
Classes in python look like:
    
    class MyFirstClass:
         pass
- class definition starts with `class` followed by a name (of our choice) identifying the class and is terminated with a colon

## Adding Attributes
We can set arbitrary attributes on an instantiated object using the dot notation:

    class Point:
        pass

    p1 = Point()
    p2 = Point()

    p1.x = 5
    p1.y = 4

    p2.x = 3
    p2.y = 6

    print(p1.x, p1.y)
    print(p2.x, p2.y)
returns:
   
    5 4
    3 6
This code creates an empty Point class with no data or behaviors. Then it creates two instances of that class and assigns each of those instances x and y coordinates to identify a point in two dimensions. All we need to do to assign a value to an attribute on an object is use the `<object>.<attribute> = <value>` syntax. This is sometimes referred to as dot notation. 

## Making it do Something
Let's model a couple of actions on our Point class. We can start with a called reset that moves the point to the origin (the origin is the point where x and y are both zero).

    class Point:
        def reset(self):
            self.x = 0
            self.y = 0

    p = Point()
    p.reset()
    print(p.x, p.y)
returns:

    0 0
**A method in Python is formatted identically to a function. It starts with the keyword def followed by a space and the name of the method. This is followed by a set of parentheses containing the parameter list (we'll discuss that self parameter in just a moment), and terminated with a colon.** The next line is indented to contain the statements inside the method. These statements can be arbitrary Python code operating on the object itself and any parameters passed in as the method sees fit.


## Talking to yourself
The one difference between methods and normal functions is that all methods have one required argument. This argument is conventionally named `self`.

The `self` argument to a method is simply a reference to the object that the method is being invoked on. We can access attributes and methods of that object as if it were any another object. This is exactly what we do inside the reset method when we set the x and y attributes of the self object.

Notice that when we call the `p.reset()` method, we do not have to pass the `self` argument into it. Python automatically takes care of this for us. It knows we're calling a method on the `p` object, so it automatically passes that object to the method.

## More Arguments
We can include one that accepts another Point object as input and returns the distance between them:

    import math

    class Point:
       def move(self, x, y):
            self.x = x
            self.y = y

        def reset(self):
            self.move(0, 0)

        def calculate_distance(self, other_point):
            return math.sqrt(
                    (self.x - other_point.x)**2 +
                    (self.y - other_point.y)**2)

    # how to use it:
    point1 = Point()
    point2 = Point()

    point1.reset()
    point2.move(5,0)
    print(point2.calculate_distance(point1))
    assert (point2.calculate_distance(point1) ==
            point1.calculate_distance(point2))
    point1.move(3,4)
    print(point1.calculate_distance(point2))
    print(point1.calculate_distance(point1))

A lot has happened here. The class now has three methods. The `move` method accepts two arguments, `x` and `y`, and sets the values on the `self` object, much like the old `reset` method from the previous example. The old `reset` method now calls `move`, since a reset is just a move to a specific known location.

The `calculate_distance` method uses the not-too-complex Pythagorean theorem to calculate the distance between two points. I hope you understand the math (`**` means squared, and `math.sqrt` calculates a square root), but it's not a requirement for our current focus, learning how to write methods.

The sample code at the end of the preceding example shows how to call a method with arguments: simply include the arguments inside the parentheses, and use the same dot notation to access the method. The test code calls each method and prints the results on the console. The `assert` function is a simple test tool; the program will bail if the statement after `assert` is `False` (or zero, empty, or `None`). In this case, we use it to ensure that the distance is the same regardless of which point called the other point's `calculate_distance` method.

## Initializing the Object
The Python initialization method is the same as any other method, except it has a special name, `__init__`. The leading and trailing double underscores mean this is a special method that the Python interpreter will treat as a special case.

Let's start with an initialization function on our `Point` class that requires the user to supply `x` and `y` coordinates when the `Point` object is instantiated:

    class Point:
        def __init__(self, x, y):
            self.move(x, y)

        def move(self, x, y):
            self.x = x
            self.y = y

        def reset(self):
            self.move(0, 0)

   # Constructing a Point
   point = Point(3, 5)
   print(point.x, point.y)

Now, the point can never go without a `y` coordinate. If we try to construct a point without including the proper initialization parameters, it will fail with a not enough arguments error similar to the one we received earlier when we forgot the `self` argument.

What if we don't want to make those two arguments required?

use the same syntax Python functions use to provide default arguments. The keyword argument syntax appends an equals sign after each variable name. If the calling object does not provide this argument, then the default argument is used instead. The variables will still be available to the function, but they will have the values specified in the argument list. Here's an example:

    class Point:
          def __init__(self, x=0, y=0):
              self.move(x, y)

The constructor function is called `__new__` as opposed to `__init__`, and accepts exactly one argument; the class that is being constructed (it is called before the object is constructed, so there is no `self` argument). It also has to return the newly created object. This has interesting possibilities when it comes to the complicated art of metaprogramming, but is not very useful in day-to-day programming. In practice, you will rarely, if ever, need to use `__new__` and `__init__` will be sufficient.

## Modules and Packages
- Modules are simply Python files, nothing more. The single file in our small program is a module. Two Python files are two modules. If we have two files in the same folder, we can load a class from one module for use in the other module.

The `import` statement is used for importing modules or specific classes or functions from modules.

ex1.

    import database
    db = database.Database()
    # Do queries on db
ex2.

    from database import Database
    db = Database()
    # Do queries on db
ex3.

    from database import Database as DB
    db = DB()
    # Do queries on db
ex4. 

    from database import Database, Query

## Organizing the Modules

A **package** is a collection of modules in a folder. The name of the package is the name of the folder. All we need to do to tell Python that a folder is a package is place a (normally empty) file in the folder named `__init__.py`. If we forget this file, we won't be able to import modules from that folder.

Let's put our modules inside an `ecommerce` package in our working folder, which will also contain a `main.py` file to start the program. Let's additionally add another package in the `ecommerce` package for various payment options. The folder hierarchy will look like this:

    parent_directory/
        main.py
        ecommerce/
            __init__.py
            database.py
            products.py
            payments/
                __init__.py
                square.py
                stripe.py

## Absolute Imports
**Absolute imports** specify the complete path to the module, function, or path we want to import. If we need access to the `Product` class inside the `products` module, we could use any of these syntaxes to do an absolute import:

    import ecommerce.products
    product = ecommerce.products.Product()

or

    from ecommerce.products import Product
    product = Product()

or 

    from ecommerce import products
    product = products.Product()
The import statements use the period operator to separate packages or modules.

## Relative Imports
**Relative imports** are basically a way of saying find a class, function, or module as it is positioned relative to the current module. For example, if we are working in the `products` module and we want to import the `Database` class from the `database` module next to it, we could use a relative import:

    from .database import Database
The period in front of database says "use the database module inside the current package".

If we were editing the paypal module inside the ecommerce.payments package, we would want to say "use the database package inside the parent package" instead. This is easily done with two periods, as shown here:

    from ..database import Database
We can use more periods to go further up the hierarchy. Of course, we can also go down one side and back up the other. We don't have a deep enough example hierarchy to illustrate this properly, but the following would be a valid import if we had an `ecommerce.contact` package containing an `email` module and wanted to import the `send_mail` function into our `paypal` module:

    from ..contact.email import send_mail


## Organizing Module Contents
Inside any one module, we can specify variables, classes, or functions. They can be a handy way to store the global state without namespace conflicts. For example, we have been importing the Database class into various modules and then instantiating it, but it might make more sense to have only one database object globally available from the database module. The database module might look like this:

    class Database:
        # the database implementation
        pass

    database = Database()
Then we can use any of the import methods we've discussed to access the `database object, for example:

    from ecommerce.database import database

A problem with the preceding class is that the `database` object is created immediately when the module is first imported, which is usually when the program starts up. This isn't always ideal since connecting to a database can take a while, slowing down startup, or the database connection information may not yet be available. We could delay creating the database until it is actually needed by calling an `initialize_database` function to create the module-level variable:

    class Database:
        # the database implementation
        pass

    database = None

    def initialize_database():
        global database
        database = Database()

The `global` keyword tells Python that the database variable inside `initialize_database` is the module level one we just defined. If we had not specified the variable as global, Python would have created a new local variable that would be discarded when the method exits, leaving the module-level value unchanged.

As these two examples illustrate, all module-level code is executed immediately at the time it is imported. However, if it is inside a method or function, the function will be created, but its internal code will not be executed until the function is called. This can be a tricky thing for scripts (such as the main script in our e-commerce example) that perform execution. Often, we will write a program that does something useful, and then later find that we want to import a function or class from that module in a different program. However, as soon as we import it, any code at the module level is immediately executed. If we are not careful, we can end up running the first program when we really only meant to access a couple functions inside that module.

To solve this, we should always put our startup code in a function (conventionally, called main) and only execute that function when we know we are running the module as a script, but not when our code is being imported from a different script. But how do we know this?

    class UsefulClass:
        '''This class might be useful to other modules.'''
        pass

    def main():
        '''creates a useful class and does something with it for our module.'''
        useful = UsefulClass()
        print(useful)

    if __name__ == "__main__":
        main()
## Who can access data

prefix it with a double underscore, `__`. This will perform name mangling on the attribute in question. This basically means that the method can still be called by outside objects if they really want to do it, but it requires extra work and is a strong indicator that you demand that your attribute remains private. For example:

    class SecretString:
        '''A not-at-all secure way to store a secret string.'''

        def __init__(self, plain_string, pass_phrase):
            self.__plain_string = plain_string
            self.__pass_phrase = pass_phrase

        def decrypt(self, pass_phrase):
            '''Only show the string if the pass_phrase is correct.'''
            if pass_phrase == self.__pass_phrase:
               return self.__plain_string
            else:
               return ''

