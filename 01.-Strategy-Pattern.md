# Definition
Defines a family of algorithms, encapsulates each one, and makes them interchangeable. Strategy lets the algorithm vary independently from the clients that uses it.

![Strategy Pattern](https://github.com/mahmudemam/Design-Patterns/blob/master/Strategy-Pattern.png)

- FlyBehavior and quackBehavior interfaces _**define a family of algorithms, encapsulate each one**_
- setFlyBehavior and setQuackBehavior _**make algorithms interchangeable**_

## Design principles used:
- FlyBehavior and quackBehavior interfaces make use of _**"Identify the aspects of your application that vary and separate them from what stays the same"**_ principle
- flyBehavior and quackBehavior variables make use of _**"Program to an interface, not an implementation"**_
- flyBehavior and quackBehavior variables make use of _**"Favor composition over inheritance" principle**_