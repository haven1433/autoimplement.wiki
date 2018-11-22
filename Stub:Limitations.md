# Public interfaces

Any non-nested public interface can be used to create a Stub. The Stub will have the same name (and namespace) as the interface, but with any leading 'I' replaced with 'Stub'. For example, `System.Windows.Input.ICommand` can be used to generate `System.Windows.Input.StubCommand` using the following command:

```
AutoImplement "System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" ICommand
```

# Public classes

Public non-nested classes can be used to create a Stub as well, but only if:
* The type does not have any protected nested types. Public, private, or internal nested types are allowed.
* The type is not sealed.
* The type has at least one public or protected constructor.

If a stub is created from a public class, then only virtual or abstract members can be overridden.