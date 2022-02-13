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





## Extending Built-ins

## Overriding and Super

## Multiple Inheritance

## The Diamond Problem

## Different Sets of Arguments

## Polymorphism

## Demystifying the magic