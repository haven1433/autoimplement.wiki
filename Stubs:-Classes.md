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

When creating overrides for a virtual method in a stub, it's sometimes desirable to call the base implementation. For this reason, AutoImplement provides extra members prefixed with 'Base' for any virtual member in the base class.

```C#
public class MyClass {
   public virtual void SomeMethod();
}

var stub = new StubMyClass {
   SomeMethod = () => {
      // do some work here
      stub.BaseSomeMethod();
   };
};
```

# Accessing base protected members

The goal of a stub is to make it possible to create custom implementations without needing to create new types. To this end, it is important to be able to do anything with the stub that you could do my making a custom subtype.

Some classes use `protected` access as a way of allowing implementations to use certain members that aren't normally exposed. Since stubs are designed to be implemented through delegates, and those delegates may need access to those protected members, AutoImplement wraps protected members in matching public members.

```C#
public class ExampleClass {
   protected void SomeMethod() { ... }
}

var stub = new StubExampleClass();
stub.SomeMethod();
```

Note that this wrapper exists for fields, properties, events, constructors, and methods. It does NOT exist for nested types. The wrapper exists even if the member is not virtual or abstract.