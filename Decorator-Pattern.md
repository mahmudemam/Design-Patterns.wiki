# Definition
Attaches additional responsibilities (behaviors) to an object dynamically. Decorators provide a flexible alternative to sub-classing for extending functionality.

![](https://github.com/mahmudemam/Design-Patterns/blob/master/Dectorator-Pattern.png)

## Notes:
- Decorators have the same super-type as the objects they decorate.
- You can use one or more decorators to wrap an object.
- Given that the decorator has the same super-type as the object it decorates, we can pass around a decorated object in place of the original (wrapped) object.
- The decorator adds its own behavior either before and/or after delegating to the object it decorates to do the rest of the job.
- Objects can be decorated at any time, so we can decorate objects dynamically at run-time with as many decorators as we like

## Example

![](https://github.com/mahmudemam/Design-Patterns/blob/master/decorator-example-1.1.png)
![](https://github.com/mahmudemam/Design-Patterns/blob/master/decorator-example-1.2.png)