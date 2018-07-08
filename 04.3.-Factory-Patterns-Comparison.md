# Intent
- Factory Method: Allow a class to defer instantiation to its subclasses.
- Abstract Factory: Create families of related objects without having to depend on their concrete classes.

# Way of creation
- Factory Method: relies on inheritance: object creation is delegated to subclasses which implement the factory method to create objects.
- Abstract Factory relies on object composition: object creation is implemented in methods exposed in the factory interface.

# Usage
- Factory Method: whenever you have one object you need to create and you want to make sure your clients create products that belong together
- Abstract Factory: whenever you have families of products you need to create and you want to make sure your clients create products that belong together

# Example
_**Factory Method:**_

![](https://github.com/mahmudemam/Design-Patterns/blob/master/Factory%20Pattern/comparison-1.png)

**_Abstract Factory:_**

![](https://github.com/mahmudemam/Design-Patterns/blob/master/Factory%20Pattern/comparison-2.png)