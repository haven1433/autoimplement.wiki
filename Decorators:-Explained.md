# Without Decorators

Let's say you have an object that works the way you want. Now you decide that you want some version of that object to behave slightly differently, usually by adding some extra behavior but without adding extra methods. You might make a subclass that adds the extra functionality. But this has a few disadvantages.

* In order to switch behaviors, you must completely change objects, potentially losing state. This usually locks you into a situation where changing objects while running is impossible, so at least part of the application has to be torn down and brought back up in order to use the new functionality.
* Acting as a subclass can be problematic if the type you're wanting to extend already has several children. You would need to create a new child for every type of subclass. The common example here is that you want both a swimming bird and a swimming mammal.
* If the basetype has several parameters, each of those parameters must also be passed to the new child type, simply so that the child can forward them to the base type. This can cause unnecessary coupling, and in the worst cases, massive code duplication.

# What are Decorators?

To get around this, we can build a type that uses the "has-a" relation instead of the "is-a" relation. That is, instead of being a child of the original type, contain the original type and implement the same interface. This provides full control over the original object and full access to its original functionality without any of the problems listed above. The implementation can be changed whenever you want without losing state just by wrapping and replacing the original object, and if multiple children extend the base type, the decorator can equally be applied to any of them with no code duplication. However, this pattern comes with its own challenge: creating a whole new type that implements the same (possible large) interface just to add a few bits of custom behavior can involve writing quite a bit of glue code.

That's where AutoImplement comes in. AutoImplement can provide automatic decorator implementations of interfaces. In these implementations, every method is virtual. A protected property exposes the wrapped object (naming it `InnerThing`, for whatever the interface name is). You can then extend this base Decorator type to override only the methods you want, and expose the wrapped object in the way that you choose, whether through a constructor, public property, or not at all.

# Using Decorators

### Example 1: Logging

One example that's often used in Aspect Oriented programming is a Logging feature. Often, adding logging doesn't mean adding any new members. But it does mean changing several existing members. This sort of cross-cutting concern can be solved in languages without aspects by employing Decorators.

For example, I might want the ability to log whenever a disposable goes out of scope. After running `AutoImplement <mscorelib GAC full name> IDisposable` and pulling in the generated Decorator, I could write the following:

```C#
public class DisposeLogger : DisposableDecorator {
   public DisposeLogger(IDisposable disposable) => InnerDisposable = disposable;
   public override void Dispose() {
      Console.WriteLine($"Calling Dispose on {InnerDisposable.ToString()}...");
      base.Dispose();
   }
}
```

This is a silly example, because IDisposable provides only a single method, so writing a decorator without using DisposableDecorator is trivial. The only shortcut you gain from using the base class is not having to declare a field for your InnerDisposable. However, the more members an interface has, the greater the benefit of having the base decorator class handle all the glue code for you.

### Example 2: Drawing Visuals

Consider you've written an interface called `IShape` with a method called `Draw` that is supposed to Draw the object to some surface. You have implementations that draw circles, rectangles, and other geometric shapes. The interfaces contains other properties to specify the width, height, and location of the object, and possibly some methods to move the object around.

Now you decide that you want the ability to put a simple border around any of those shapes. Then you could use AutoImplement to create `ShapeDecorator` and extend it to override only the `Draw` method, leaving everything else the same. Now you have a simple composition object, that lets you put your border around any of the shapes, without implementing a child class for each shape or coming up with a new interface. Your BorderedShape behaves just like any other IShape, because it is one... just without having to give all the details itself.
