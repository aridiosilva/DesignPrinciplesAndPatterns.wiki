# Design Principles And Patterns wiki

"The only software documentation that actually seems to satisfy the criteria of an engeneering design is the source code listings" - Jack Reevis

## COHESION

Is the force thad binds together the code responsible to a single actor.

## Summary of the Principles of Object-Oriented Design

"The Source Code is the Design" (Uncle Bob C. Martin)

- ***SRP - Single Responsability Principle***  -  A class should have only one reason to change
- ***OCP - Open-Closed Principle*** - Classes should be open for extension, but closed for modification
- ***LSP - Liskov Substitution Principle*** - Subtypes must be substitutable for their base types
- ***ISP - Interface Segregation Principle*** - Clients should not be forced to depend upon methods that they do no use. Interfaces belong to clients, not do hierarchies.
- ***DIP - Depedency Inversion Principle*** - Abstractions should not depend upon details. Details should depend upon abstractions.
- ***REP - Release - Reuse Equivalency Principle*** - The granule of reuse is the granule of release
- ***CCP - Common Closure Principle*** - The classes in a package should be closed together against the same kinds of changes. A change that affects a closed package affects all the classes in that package no other packages.
- ***CRP - Common Reuse Principle*** - The classes in a package are reused together. If you reuse one of the classes in a package, you reuse them all.
- ***ADP - Acyclic Deependencies Principle*** - Allow no cycles in the package dependency graph.
- ***SDP Stable Dependencies Principle*** - Depend in the direction of stability.
- ***SAP - Stable Abstraction Principle*** - A package should be as abstract as it is stable.
 
# SOLID Principles

The text in this Wiki is writeen based on the following Books:

- Book Agile Software Development: Principles, Patterns, and Practices by Uncle Bob C. Martin and published in 2002
- Book Clean Architecture - A Handbook of Agile Software Craftsmanship by Uncle Bob C. Marting and published in 2017

## SRP - Single Responsability Principle

A classe should have one, and only one, reason to change. In the context of the SRP, a responsability is "a reason to change". If there are more than one motive for changing a class, then that class has more than one responsability, in this case is violating the SRP Principle.

- One class shoudl have one and only one responsability over the application´s functionality;
- We should write, change and maintain a class only for one purpose;
- A module should have one, and only one, reason to change;
- A module should be responsible to one, only one, user or stakeholder;
- A module should be responsible to one, and only one, actor;
- Considre Module as just a source file in the above definitions;
- The best way to understand this principle is by looking at the symptoms of vilating it;
- Cohesion is the force thar binds together the code responsible to a single actor;
- Single Responsability is about methods and classes. At the component level it becomes the COMMON CLOSURE PATTERN;
- We should design each class to attend just only one actor - this way we can be sure that we are not violating the SRP Principle;

## OCP - Open-Closed Principle

Software systems to be easy to change, hey must be designed to allow the behavior of those systems to be changing by adding new code, rather than changinh existing one.

- The OCP is the driving forces behind the architecture of systems" (Uncle Bob C. Martin)
- If a component A should be protected from changes in component B, then component B should depend on component A (
- A software artifact should be open extension but closed for modification;
- the goal of OCP is to mmake the system easy ti extend without incurring a high impact of change
- This goal is accomplished by partitioning the system into compoenents, and arranging thos components into a dependency hierarchy that protects higher-level components from changes in lower-level components;

## LSP - Liskov Substitution Principle

To build software systems from interchangeable parts, those parts must adhere to a contract that allows those parts to be substituted one for another.

- Derived classes must be substitutable for their base classes.
- Subtypers must be substitutable for their base types.
- Supposing object S is a subtype of object T, then objects of type T may be replaced with objects of type S without altering any of the desirable properties of T.

 -  Don’t change the behavior of the parent or base class in derived classes

The Liskov Substitution Principle (LSP) is a concept in Object Oriented Programming and one of the SOLID principles that was initially introduced by Barbara Liskov in a 1987. This principle states that if a class inherits from a Base class, then the reference to the Base class should be able to be replaced by a Derived class without affecting the functionality of the program. If we inherit from a class, creating a child class, we must make sure that the new derived class only extends functionality without replacing or modifying any of the functionality of the base class. Otherwise the new class could produce undesired effects. In other words you should never modify the behavior of the parent or base class from within derived classes.

In dynamic languages like Ruby, the Liskov principle (LSP) works slightly differently because Ruby less rigidly enforces how types work (so-called “Duck Typing”) as opposed to a language like Java, where type safety is enforced by the compiler. This means that LSP winds up applying more to the messages an object responds to rather than its type.

Imagine a situation like this:

class Person
  def talk(words:)
    words
  end
end

class Politician < Person
  def talk
    "Empty promises" 
  end
end

According to LSP the following should both work

class HonestPerson < Person
  def talk_honestly
    talk(words: "Talking honestly")
  end
end

class HonestPerson < Politician
  def talk_honestly
    talk(words: "Talking honestly")
  end
end

But this will never work because Politician has corrupted the behaviour of the Person class. So an HonestPerson can no longer be a Politician. The Politician class is clearly breaking the Liskov substitution principle because it is modifying the person’s behaviour and as a consequence Person is no longer substitutable by a Politician. The talk method was originally defined in the Person class and according to LSP, derived classes should never change the parent class’ behaviour. Because Politician has changed the behaviour of the talk method, when inheriting from Politician, HonestPerson can no longer call the talk method in the same way he did when inheriting from Person class. The second call (inheriting from Politician) in this particular case, will even cause an error because the talk method defined in Politician class does not accept any arguments. If you need to change the parent behaviour, this is a clear sign that this behavior is more likely in the wrong abstraction and you should consider moving it somewhere else.

We should remember that inheritance should be used for specialization. Specialization means creating new subclasses from an existing class so the subclasses can share some behaviour. With this in mind, let’s fix the previous example. I know that is very difficult to fix a politician, but I’m going to do my best to achieve the impossible.

class Person
  def talk(words:)
    words
  end
end

class Politician < Person
  def empty_promises
    talk(words: "Empty promises")
  end
end

So now the following will work:

class HonestPerson < Person
  def talk_honestly
    talk(words: "Talking honestly")
  end
end

class HonestPerson < Politician
  def talk_honestly
    talk(words: "Talking honestly")
  end
end

The new implementation of Politician now respects the Person interface. The LSP is no longer violated, and as a consequence the Politician class is no longer breaking LSP so he can now behave like a Person. We can now interchange both classes without breaking any existing functionality.

Final thoughts

A Politician would do anything to keep lying to us, and even if we try really hard, they will find a way to keep lying. All jokes aside though, the first consequence of not using LSP is that class hierarchies become a mess. If the class hierarchy grows, it will become more and more complicated to know about the behaviour of the child classes. Secondly, unit tests for the superclass would never succeed for the subclass. The code that uses your type will have to have explicit knowledge of the internal workings of derived types to treat them differently. This tightly couples your code and generally makes the implementation harder to use consistently, and also more difficult to change. In the worst case scenario, LSP violations will introduce bugs in your system because you can’t rely anymore in derived classes. LSP is very easy to break if we don’t pay attention to our derived classes, and this can cause a lot of trouble in the feature. As we can see, there are plenty of things that can go wrong when breaking the LSP, so pay attention to your derived classes and try to avoid breaking the LSP.


### ISP - Interface Segregation Principle

Avoid depending on things that you don´t use.

- Make fine-grained interfaces that are client specific.

### DIP - Dependency Inversion Principle

The code that implement high-level policy should not depend on the code that implements low-level details. Rather, details should depend on policies.

- Depend on abstraction, not on concretion.


