# Chapter 1: Object oriented Design
Def: an object is a collection of data and associated behaviors.

## Objects and Classes

For example, we can assume that apples go in barrels and oranges go in baskets.
Now, we have four kinds of objects: apples, oranges, baskets, and barrels. In object-oriented modeling, the term used for kind of object is class. So, in technical terms, we now have four classes of objects.

What's the difference between an object and a class? Classes describe objects. They are like blueprints for creating an object. You might have three oranges sitting on the table in front of you. Each orange is a distinct object, but all three have the attributes and behaviors associated with one class: the general class of oranges.

The relationship between the four classes of objects in our inventory system can be described using a Unified Modeling Language (invariably referred to as UML).

an Orange is somehow associated with a Basket and that an Apple is also somehow associated with a Barrel. Association is the most basic way for two classes to be related.

## Data describes objects

 Data typically represents the individual characteristics of a certain object. A class can define specific sets of characteristics that are shared by all objects of that class. Any specific object can have different data values for the given characteristics.

Attributes are frequently referred to as members or properties.

 Attribute types are often primitives that are standard to most programming languages, such as integer, floating-point number, string, byte, or Boolean. However, they can also represent data structures such as lists, trees, or graphs, or most notably, other classes. This is one area where the design stage can overlap with the programming stage.

## Behaviors are actions
Behaviors are actions that can occur on an object. The behaviors that can be performed on a specific class of objects are called **methods**. At the programming level, methods are like functions in structured programming, but they magically have access to all the data associated with this object. Like functions, methods can also accept **parameters** and return **values**.

Parameters to a method are a list of objects that need to be passed into the method that is being called (the objects that are passed in from the calling object are usually referred to as arguments). These objects are used by the method to perform whatever behavior or task it is meant to do. Returned values are the results of that task.

Adding models and methods to individual objects allows us to create a system of interacting objects. Each object in the system is a member of a certain class. These classes specify what types of data the object can hold and what methods can be invoked on it. The data in each object can be in a different state from other objects of the same class, and each object may react to method calls differently because of the differences in state.

## Hiding details and creating the public interface

The key purpose of modeling an object in object-oriented design is to determine what the public interface of that object will be. The interface is the collection of attributes and methods that other objects can use to interact with that object.

This process of hiding the implementation, or functional details, of an object, is suitably called information hiding. It is also sometimes referred to as encapsulation, but encapsulation is actually a more all-encompassing term. Encapsulated data is not necessarily hidden. 

**Abstraction** (the process of encapsulating information with separate public and private interfaces. The private interfaces can be subject to information hiding.) is another object-oriented concept related to encapsulation and information hiding. Simply put, abstraction means dealing with the level of detail that is most appropriate to a given task. It is the process of extracting a public interface from the inner details.

Example:  A driver of a car needs to interact with steering, gas pedal, and brakes. The workings of the motor, drive train, and brake subsystem doesn't matter to the driver. A mechanic, on the other hand, works at a different level of abstraction, tuning the engine and bleeding the breaks.

## Composition
most design patterns rely on two basic object-oriented principles known as composition and inheritance. 

**Composition** is the act of collecting several objects together to create a new one. Composition is usually a good choice when one object is part of another object.

ou could argue that pieces are not part of the chess set because you could replace the pieces in a chess set with a different set of pieces. While this is unlikely or impossible in a computerized version of chess, it introduces us to aggregation.

Aggregation is almost exactly like composition. The difference is that aggregate objects can exist independently. It would be impossible for a position to be associated with a different chess board, so we say the board is composed of positions. But the pieces, which might exist independently of the chess set, are said to be in an aggregate relationship with that set.

Another way to differentiate between aggregation and composition is to think about the lifespan of the object. If the composite (outside) object controls when the related (inside) objects are created and destroyed, composition is most suitable. If the related object is created independently of the composite object, or can outlast that object, an aggregate relationship makes more sense. Also, keep in mind that composition is aggregation; aggregation is simply a more general form of composition. Any composite relationship is also an aggregate relationship, but not vice versa.
## Inheritance
The is a relationship is formed by **inheritance**. Inheritance is the most famous, well-known, and over-used relationship in object-oriented programming. Inheritance is sort of like a family tree. 

For example, there are 32 chess pieces in our chess set, but there are only six different types of pieces (pawns, rooks, bishops, knights, king, and queen), each of which behaves differently when it is moved. All of these classes of piece have properties, such as color and the chess set they are part of, but they also have unique shapes when drawn on the chess board, and make different moves. Let's see how the six types of pieces can inherit from a Piece class.

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781784398781/files/graphics/8781OS_01_11.jpg)
The hollow arrows indicate that the individual classes of pieces inherit from the Piece class. All the subtypes automatically have a chess_set and color attribute inherited from the base class. Each piece provides a different shape property (to be drawn on the screen when rendering the board), and a different move method to move the piece to a new position on the board at each turn.

We actually know that all subclasses of the Piece class need to have a move method; otherwise, when the board tries to move the piece, it will get confused. It is possible that we would want to create a new version of the game of chess that has one additional piece (the wizard). Our current design allows us to design this piece without giving it a move method. The board would then choke when it asked the piece to move itself.

We can implement this by creating a dummy move method on the Piece class. The subclasses can then override this method with a more specific implementation. The default implementation might, for example, pop up an error message that says: That piece cannot be moved.

Overriding methods in subtypes allows very powerful object-oriented systems to be developed. 

All we need to do is specify that the move method is required in any subclasses. This can be done by making Piece an abstract class with the move method declared abstract. Abstract methods basically say, "We demand this method exist in any non-abstract subclass, but we are declining to specify an implementation in this class."

## Inheritance provides abstraction
Polymorphism is the ability to treat a class differently depending on which subclass is implemented.

## Multiple inheritance
Object-oriented design can also feature such multiple inheritance, which allows a subclass to inherit functionality from multiple parent classes. In practice, multiple inheritance can be a tricky business, and some programming languages (most notably, Java) strictly prohibit it. However, multiple inheritance can have its uses. Most often, it can be used to create objects that have two distinct sets of behaviors. 

# Chapter 2: Objects in Python
## Creating Python Classes
Classes in python look like:
    
    class MyFirstClass:
         pass
- class definition starts with `class` followed by a name (of our choice) identifying the class and is terminated with a colon

### Adding Attributes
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

### Making it do Something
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


### self
The one difference between methods and normal functions is that all methods have one required argument. This argument is conventionally named `self`.

The `self` argument to a method is simply a reference to the object that the method is being invoked on. We can access attributes and methods of that object as if it were any another object. This is exactly what we do inside the reset method when we set the x and y attributes of the self object.

Notice that when we call the `p.reset()` method, we do not have to pass the `self` argument into it. Python automatically takes care of this for us. It knows we're calling a method on the `p` object, so it automatically passes that object to the method.

### More Arguments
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

### Initializing the Object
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

### Organizing the Modules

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

### Absolute Imports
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

### Relative Imports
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


# Chapter 3: When Objects Are Alike
## Basic Inheritance

All python classes are subclasses of the special class named `object`. This class allows python to treat all objects the same way.

If we don't explicitly inherit from, a different class, our classes will automatically inherit from `object`. However, we can openly state that our class derives from `object`.

    class MySubClass(object):
        pass
This is an example of inheritance.

If we don't explicitly provide a different superclass, python automatically inherits from `object`. A superclass/parent class is a class that is being inherited from. A subclass is a class that is inheriting from a superclass. The superclass is `object`, and `MySubClass` is the subclass.

The simplest use of inheritance is to add functionality to an existing class._start with a simple contact manager that tracks the name and e-mail address of several people. The contact class is responsible for maintaining a list of all contacts in a class variable, and for initializing the name and address for an individual contact:_

    class Contact:
        all_contacts = []

        def __init__(self, name, email):
            self.name = name
            self.email = email
            Contact.all_contacts.append(self)

This example introduces us to class variables. The all_contacts list, because it is part of the class definition, is shared by all instances of this class. This means that there is only one Contact.all_contacts list, which we can access as Contact.all_contacts. Less obviously, we can also access it as self.all_contacts on any object instantiated from Contact. If the field can't be found on the object, then it will be found on the class and thus refer to the same single list.

This is a simple class that allows us to track a couple of pieces of data about each contact. But what if some of our contacts are also suppliers that we need to order supplies from? We could add an order method to the Contact class, but that would allow people to accidentally order things from contacts who are customers or family friends. Instead, let's create a new Supplier class that acts like our Contact class, but has an additional order method:

    class Supplier(Contact):
        def order(self, order):
            print("If this were a real system we would send "
                    "'{}' order to '{}'".format(order, self.name))

### Extending Built-ins
An interesting use of inheritance is adding functionality to built-in classes. In the Contact class seen earlier, we are adding contacts to a list of all contacts. What if we also wanted to search that list by name? Well, we could add a method on the Contact class to search it, but it feels like this method actually belongs to the list itself. We can do this using inheritance:

    class ContactList(list):
        def search(self, name):
            '''Return all contacts that contain the search value
            in their name.'''
            matching_contacts = []
            for contact in self:
                if name in contact.name:
                    matching_contacts.append(contact)
            return matching_contacts

    class Contact:
        all_contacts = ContactList()
    
        def __init__(self, name, email):
            self.name = name
            self.email = email
            self.all_contacts.append(self)
Instead of instantiating a normal list as our class variable, we create a new ContactList class that extends the built-in list. Then, we instantiate this subclass as our all_contacts list. We can test the new search functionality as follows:

    >>> c1 = Contact("John A", "johna@example.net")
    >>> c2 = Contact("John B", "johnb@example.net")
    >>> c3 = Contact("Jenna C", "jennac@example.net")
    >>> [c.name for c in Contact.all_contacts.search('John')]
    ['John A', 'John B']
To change the built-in syntax [] into something we can inherit from we creating an empty list with [] is actually a shorthand for creating an empty list using list(); the two syntaxes behave identically:

    >>> [] == list()
    True
In reality, the [] syntax is actually so-called syntax sugar that calls the list() constructor under the hood. The list data type is a class that we can extend. In fact, the list itself extends the object class:

    >>> isinstance([], object)
    True
We can extend the dict class, which is, similar to the list, the class that is constructed when using the {} syntax shorthand:

    class LongNameDict(dict):
        def longest_key(self):
            longest = None
            for key in self:
                if not longest or len(key) > len(longest):
                    longest = key
            return longest
Most built-in types can be similarly extended. Commonly extended built-ins are object, list, set, dict, file, and str. Numerical types such as int and float are also occasionally inherited from.

### Overriding and Super
Our contact class allows only a name and an e-mail address. This may be sufficient for most contacts, but what if we want to add a phone number for our close friends? we can do this easily by just setting a phone attribute on the contact after it is constructed. But if we want to make this third variable available on initialization, we have to override __init__. Overriding means altering or replacing a method of the superclass with a new method (with the same name) in the subclass. No special syntax is needed to do this; the subclass's newly created method is automatically called instead of the superclass's method. For example:

    class Friend(Contact):
        def __init__(self, name, email, phone):
            self.name = name
            self.email = email
            self.phone = phone
Any method can be overridden, not just __init__. Before we go on, however, we need to address some problems in this example. Our Contact and Friend classes have duplicate code to set up the name and email properties; this can make code maintenance complicated as we have to update the code in two or more places. More alarmingly, our Friend class is neglecting to add itself to the all_contacts list we have created on the Contact class.

What we really need is a way to execute the original __init__ method on the Contact class. This is what the super function does; it returns the object as an instance of the parent class, allowing us to call the parent method directly:

    class Friend(Contact):
        def __init__(self, name, email, phone):
            super().__init__(name, email)
            self.phone = phone
This example first gets the instance of the parent object using super, and calls __init__ on that object, passing in the expected arguments. It then does its own initialization, namely, setting the phone attribute.

A super() call can be made inside any method, not just __init__. This means all methods can be modified via overriding and calls to super. The call to super can also be made at any point in the method; we don't have to make the call as the first line in the method. For example, we may need to manipulate or validate incoming parameters before forwarding them to the superclass.

## Multiple Inheritance
Multiple inheritance is a touchy subject. In principle, it's very simple: a subclass that inherits from more than one parent class is able to access functionality from both of them. In practice, this is less useful than it sounds and many expert programmers recommend against using it.

The simplest and most useful form of multiple inheritance is called a mixin. A mixin is generally a superclass that is not meant to exist on its own, but is meant to be inherited by some other class to provide extra functionality. For example, let's say we wanted to add functionality to our Contact class that allows sending an e-mail to self.email. Sending e-mail is a common task that we might want to use on many other classes. So, we can write a simple mixin class to do the e-mailing for us:

    class MailSender:
        def send_mail(self, message):
            print("Sending mail to " + self.email)
            # Add e-mail logic here

This class doesn't do anything special (in fact, it can barely function as a standalone class), but it does allow us to define a new class that describes both a Contact and a MailSender, using multiple inheritance:

    class EmailableContact(Contact, MailSender):
        pass

The Contact initializer is still adding the new contact to the all_contacts list, and the mixin is able to send mail to self.email so we know everything is working.

Multiple inheritance works all right when mixing methods from different classes, but it gets very messy when we have to call methods on the superclass. There are multiple superclasses. How do we know which one to call? How do we know what order to call them in?

Inheritance is also a viable solution, and that's what we want to explore. Let's add a new class that holds an address. We'll call this new class "AddressHolder" instead of "Address" because inheritance defines an is a relationship. It is not correct to say a "Friend" is an "Address" , but since a friend can have an "Address" , we can argue that a "Friend" is an "AddressHolder". Later, we could create other entities (companies, buildings) that also hold addresses. Here's our AddressHolder class:

    class AddressHolder:
        def __init__(self, street, city, state, code):
            self.street = street
            self.city = city
            self.state = state
            self.code = code

### The Diamond Problem

We can use multiple inheritance to add this new class as a parent of our existing Friend class. The tricky part is that we now have two parent __init__ methods both of which need to be initialized. And they need to be initialized with different arguments. How do we do this? Well, we could start with a naive approach:

    class Friend(Contact, AddressHolder):
        def __init__(
            self, name, email, phone,street, city, state, code):
            Contact.__init__(self, name, email)
            AddressHolder.__init__(self, street, city, state, code)
            self.phone = phone
we directly call the __init__ function on each of the superclasses and explicitly pass the self argument. This example technically works; we can access the different variables directly on the class. But there are a few problems.

First, it is possible for a superclass to go uninitialized if we neglect to explicitly call the initializer. This could cause hard-to-debug program crashes in common scenarios.

Second, and more sinister, is the possibility of a superclass being called multiple times because of the organization of the class hierarchy. Look at this inheritance diagram:

![](https://lh3.googleusercontent.com/7L2WgERGLaphahzJZJSl4slG0O-LuTeZywZjcMz9go082Gk98iPah0AOptWL09-BjEbkK0wvOjVUsXreDyov_RqWesqC5DZ9uCasGnh6W90IG3h_fENqm3ZdM2WCzu2uSIaqRVoUcyQg6eJyhi0CmFb2bZZ98_d-_kNVxT-DgZz5Us72FQoITgmfOSRMQbh4zN76oYBzBSwyMST641XmGwZP87agPiYEiGbdxxKrQEh5ZncCCFzrBIqkHdr5SSnGYhpi31ajH8hTEwG0WX_O-fTV9_feRuBJ97J82g8zSqoHPdnCYPz0Km73e1iTGYFnWnapZ9YZcIq5LbX2H93-Eg0NJZmS1Kxcdt7U3R_iN9DCNaotXxc_TUNCZlXrMetdWIIL9qcYXouo1DAOWItMyp1ro7V-VexbPwLrWwLgbB0VFyrIB9ncFKwVAqh4PQVFQqsuUyBdIW_DkNSb3y3Kvd41zPbST-7mUFzD2XUw1pR0_ZWtsnrvi3VdbDHto7YWQkukctDTmMXPYr1vXEYi_GXs-JbuuxRAkUL4g-26oSdLt8vCr-0Bm2iSOPTU_BcgKQtbOjePU__-y5IGcBkSpbvpJaXWIUN26o6XUtXzPk8R_24FmtEwE5-MS3ENJ62O9Im_kM2_R0bBrXAWtzSGun4zuERaXk_aWVdo27Brh9b5fJN6tsP16syxDx23McLlKdxLzo8jcLOJxin6RE3Vo2Cm=w504-h471-no?authuser=0)

The __init__ method from the Friend class first calls __init__ on Contact, which implicitly initializes the object superclass (remember, all classes derive from object). Friend then calls __init__ on AddressHolder, which implicitly initializes the object superclass again. This means the parent class has been set up twice. With the object class, that's relatively harmless, but in some situations, it could spell disaster. Imagine trying to connect to a database twice for every request!

Let's look at a second contrived example that illustrates this problem more clearly. Here we have a base class that has a method named call_me. Two subclasses override that method, and then another subclass extends both of these using multiple inheritance. This is called diamond inheritance because of the diamond shape of the class diagram:

![](https://lh3.googleusercontent.com/qtEWuwqjSCUq7TWxmJr_8NzwMd28lKjw15iykgcbVH_pQIG3UweDioQu7RhjMRU8t73XAM_SSRT0qiAMUbsWinTwmF8B3IXA0x43LVGNdnOal5EA6W08pmBY0vrmGGkp0vXEpDSGMxyBJiem3gNa6a4BGrXO0QRSeRa5482Gm-JCCnwgU4PM853BNkShmnTULk_95XRHKbxvVdY1nTjHfPg0pb3mWzzPQ0VudUrPiQdIfCdxnOclFI2p9EYOAheTkwyoBCJ2k5H7PJ_s5nMuW4ij0aIa3F8eGqzu-6kl1xSxWpAbvJNSefQw3RIs7_Qp_BN0vPWN65FJ01xfQfROpMTo1cwp906FH3mLXecA6Mr7PWaUaQWQr4jEVFf96BJVKbbzdJn9XytzA1f0BIK00-90_lwMRL5PJ5fzE0ykzKuaaeR8_1h8bepcaFyLnqlpnFvi1I6isolGjWsA20RfDZLdxzcvHvnYxY1STXwbr5rMhL-019KTr05YmzrjBUSLsKcZXRSCed9bqzEW7vTm8Kp4F22w9JbIm4uUtMWztfyYI1NCsN3NxzpYyk3C0lnNc9zoB_npSjP1lsdtSA3x6lkA9TriH_PmpuBDmeSFQz_l8SOH1SH6J7aUkaL76QUQ6bkrBgc1OFhY1TIx1bdCkxrGsOfFmzAiOdK_mgRuIaGn8RIb8ZsXteYskDtNQV4IEevrmqmQbc1qkE78pMI5kQa6=w509-h469-no?authuser=0)

Let's convert this diagram to code; this example shows when the methods are called:

    class BaseClass:
        num_base_calls = 0
        def call_me(self):
            print("Calling method on Base Class")
            self.num_base_calls += 1

    class LeftSubclass(BaseClass):
        num_left_calls = 0
        def call_me(self):
            BaseClass.call_me(self)
            print("Calling method on Left Subclass")
            self.num_left_calls += 1

    class RightSubclass(BaseClass):
        num_right_calls = 0
        def call_me(self):
            BaseClass.call_me(self)
            print("Calling method on Right Subclass")
            self.num_right_calls += 1

    class Subclass(LeftSubclass, RightSubclass):
        num_sub_calls = 0
        def call_me(self):
            LeftSubclass.call_me(self)
            RightSubclass.call_me(self)
            print("Calling method on Subclass")
            self.num_sub_calls += 1
This example simply ensures that each overridden call_me method directly calls the parent method with the same name. It lets us know each time a method is called by printing the information to the screen. It also updates a static variable on the class to show how many times it has been called. If we instantiate one Subclass object and call the method on it once, we get this output:

    >>> s = Subclass()
    >>> s.call_me()
    Calling method on Base Class
    Calling method on Left Subclass
    Calling method on Base Class
    Calling method on Right Subclass
    Calling method on Subclass
    >>> print(
    ... s.num_sub_calls,
    ... s.num_left_calls,
    ... s.num_right_calls,
    ... s.num_base_calls)
    1 1 1 2
Thus we can clearly see the base class's call_me method being called twice. This could lead to some insidious bugs if that method is doing actual work—like depositing into a bank account—twice.

The thing to keep in mind with multiple inheritance is that we only want to call the "next" method in the class hierarchy, not the "parent" method. In fact, that next method may not be on a parent or ancestor of the current class. The super keyword comes to our rescue once again. Indeed, super was originally developed to make complicated forms of multiple inheritance possible. Here is the same code written using super:

    class BaseClass:
        num_base_calls = 0
        def call_me(self):
            print("Calling method on Base Class")
            self.num_base_calls += 1

    class LeftSubclass(BaseClass):
        num_left_calls = 0
        def call_me(self):
            super().call_me()
            print("Calling method on Left Subclass")
            self.num_left_calls += 1

    class RightSubclass(BaseClass):
        num_right_calls = 0
        def call_me(self):
            super().call_me()
            print("Calling method on Right Subclass")
            self.num_right_calls += 1

    class Subclass(LeftSubclass, RightSubclass):
        num_sub_calls = 0
        def call_me(self):
            super().call_me()
            print("Calling method on Subclass")
            self.num_sub_calls += 1
The change is pretty minor; we simply replaced the naive direct calls with calls to super(), although the bottom subclass only calls super once rather than having to make the calls for both the left and right. The change is simple enough, but look at the difference when we execute it:

    >>> s = Subclass()
    >>> s.call_me()
    Calling method on Base Class
    Calling method on Left Subclass
    Calling method on Base Class
    Calling method on Right Subclass
    Calling method on Subclass
    >>> print(s.num_sub_calls, s.num_left_calls, s.num_right_calls, s.num_base_calls)
    1 1 1 1
Looks good, our base method is only being called once. But what is super() actually doing here? Since the print statements are executed after the super calls, the printed output is in the order each method is actually executed. Let's look at the output from back to front to see who is calling what.

First, call_me of Subclass calls super().call_me(), which happens to refer to LeftSubclass.call_me(). The LeftSubclass.call_me() method then calls super().call_me(), but in this case, super() is referring to RightSubclass.call_me().

Pay particular attention to this: the super call is not calling the method on the superclass of LeftSubclass (which is BaseClass). Rather, it is calling RightSubclass, even though it is not a direct parent of LeftSubclass! This is the next method, not the parent method. RightSubclass then calls BaseClass and the super calls have ensured each method in the class hierarchy is executed once.

### Different Sets of Arguments

## Polymorphism

## Abstract Base Classes

### Using an Abstract Base Class

### Creating an Abstract Base Class

### Demystifying the magic

# Chapter 4: Expecting the Unexpected
## Raising exceptions
### Raising an exception
### The effects of an exception
### Handling exceptions
### The exception hierarchy
### Defining our own exceptions