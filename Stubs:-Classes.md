# Assigning implementation before the constructor.

Classes have the ability to call virtual and abstract members during their constructor. For that reason, it may be desirable to inject an implementation into a Stub before that stub's constructor is called.

```C#
public abstract class PoorlyImplementedAbstractClass
{
   public abstract string ConfigureSomething();

   public PoorlyImplementedAbstractClass(int number) {
      ConfigureSomething();      // we want to inject behavior here
   }
}
```
To allow for this, Stubs generated from classes have additional static methods, one per constructor, that return an `IDisposable`. These methods allow you to inject implementations within the using statement, and call the constructor at the end of the using statement.
```C#
StubPoorlyImplementedAbstractClass stub;
using (StubPoorlyImplementedAbstractClass.DeferConstruction(7, out stub)) {
   stub.ConfigureSomething = () => "race car";
}
// The constructor was called at the end of the using statement.
// It's called with the arguments passed in at the start of the using statement.
```

# Accessing base virtual implementations

# Accessing base protected members
