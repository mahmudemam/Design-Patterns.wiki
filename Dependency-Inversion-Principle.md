Sounds a lot like **“Program to an interface, not an implementation,”** right? It is similar;
However, the Dependency Inversion Principle makes an even stronger statement about abstraction. It suggests that our high-level components should not depend on our low-level components; rather, they should both depend on abstractions.

The following diagram shows how high-level components depend on our low-level components:

![](https://github.com/mahmudemam/Design-Patterns/blob/master/principles/dependency-inversion/noinversion.png)

The following diagram shows how the dependency inversion is applied:

![](https://github.com/mahmudemam/Design-Patterns/blob/master/principles/dependency-inversion/inversion.png)

Where’s the “inversion” in Dependency Inversion Principle?
The “inversion” in the name Dependency Inversion Principle is there because it inverts the way you typically might think about your OO design. Look at the previous diagram, notice that the low-level components now depend on a higher level abstraction.

Likewise, the high-level component is also tied to the same abstraction. So, the top-to-bottom dependency chart we drew a couple of pages back has inverted itself, with both high-level and low-level modules now depending on the abstraction.

# Guidelines to follow

![](https://github.com/mahmudemam/Design-Patterns/blob/master/principles/dependency-inversion/guidelines-to-follow.png)