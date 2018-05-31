# Definition (A subject for observation)
Defines a one-to-many relationship dependency between objects, so that when one object changes state, all its dependents are notified and updated automatically.

![](https://github.com/mahmudemam/Design-Patterns/blob/master/Observer-Pattern.png)

- Subject is also known as Observabele
- Subject interface is the one whose state is changing, Observer interface is the one who is interested in the state changed of the Subject "a one-to-many relationship"

# Design principles used:
- registerObserver and removeObserver methods make use of _**"Identify the aspects of your application that vary and separate them from what stays the same"**_ principle, in which the number of Observers can be vary
- Subject and Observer interfaces make use of _**"Program to an interface, not an implementation"**_
- Subject keeps reference to Observers make use of _**"Favor composition over inheritance" principle**_
- Subject and Observer interfaces make use of _**"Strive for loosely coupled designs between objects that interact"**_