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

## Extending Built-ins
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

## Overriding and Super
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

## The Diamond Problem

## Different Sets of Arguments

## Polymorphism

## Demystifying the magic