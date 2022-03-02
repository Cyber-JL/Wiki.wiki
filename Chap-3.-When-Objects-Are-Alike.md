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

## The Diamond Problem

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

## Different Sets of Arguments

## Polymorphism

## Demystifying the magic