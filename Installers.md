The following base classes are included for installing services into the container. All services are registered as transient by default but you can explicitly specify using the `[Transient]` and `[Singleton]` attributes on the type.

## InstallerBase

Installs all services in the assembly that inherit from the specified interface.

**Example:**

```c#
public class FooInstaller : InstallerBase<IFoo, FooInstaller>
{
}
```

The installer will install all types in the assembly that inherit from IFoo.

## NamedTypeInstallerBase

Installs services implementing a specified interface which provides a static property to determine the name against which they should be registered in the container.

**Example:**

```c#
public class FooInstaller : NamedTypeInstallerBase<IFoo, FooInstaller>
{
    public FooInstaller() : base("ContentType")
    {
    }
}
```

The installer will look for types in the assembly that implement `IFoo`. For each of those types it looks for a static property `ContentType` (which should have return type of string) and register the instance in the container against the string returned by `ContentType`.

## NamespaceInstaller

Installs all services in the given partial namespace. The services are registered in the container against their default interface*. 

**Example:**

```c#
public class FooInstaller : NamespaceInstallerBase<FooInstaller>
{
    public FooInstaller() : base("Foo")
    {
    }
}
```

The installer will install all services in the assembly that have "Foo" anywhere in their namespace.

## SuffixInstallerBase

Installs all services where the service's name ends with the given suffix. The services are registered in the container against their default interface*. 

**Example:**

```c#
public class BarInstaller : SuffixInstallerBase<BarInstaller>
{
    public BarInstaller() : base("Bar")
    {
    }
}
```

The installer will install all services in the assembly where the service's name ends in "Bar"

## ContentFactory

Registers content into the container against a `contentType` string. A custom installer can then be used to register all required content.

When using the `GetContentFor(string contentType)` method, it will first try to match against the full `contentType` string. If this fails, it will fallback by trying substrings of the `contentType` by removing sections of the string seperated by a `.` until either a match is found or there or no substrings left.

**Example:**

```c#
public class SerializerFactory : ContentFactory<ISerializer>, ISerializerFactory
{
    private const string Extension = "+Serializer";

    public override void RegisterContentFor<TInstance>(string contentType)
    {
        base.RegisterContentFor<TInstance>(contentType + Extension);
    }

    public override ISerializer GetContentFor(string contentType)
    {
        return base.GetContentFor(contentType + Extension);
    }
}
```

```c#
public class SerializerFactoryInstaller : IInstaller
{
    public void Install(IContainer container)
    {
        var serializerFactory = new SerializerFactory();
              container.Register(Component.For<ISerializerFactory>).Instance(serializerFactory).LifeStyle.Singleton);

        RegisterDefaultContent(serializerFactory);
    }

    private static void RegisterDefaultContent(SerializerFactory serializerFactory)
    {
        serializerFactory.RegisterContentFor<FooSerializer>(Foo.ContentType);
        serializerFactory.RegisterContentFor<BarSerializer>(Bar.ContentType);
        serializerFactory.RegisterContentFor<FooBarSerializer>(Bar.ContentType);
    }
}
```

In the example we are registering content for `FooSerializer`, `BarSerializer` and `FooBarSerializer` - all of which would inherit from an `ISerializer` interface.

If `Foo.ContentType` was `"Foo"`, `Bar.ContentType` was `"Bar"`, and `FooBar.ContentType` was `"Foo.Bar"`:

* `SerializerFactory.GetContentFor("Foo")` will return `FooSerializer`
* `SerializerFactory.GetContentFor("Foo.Bar")` will return `FooBarSerializer`
* `SerializerFactory.GetContentFor("Foo.Bar.Baz")` will fallback and return `FooBarSerializer`

***



### *Default Interface

The default interface is the interface which follows the naming convention of `I` + service name.

For example, with the type `FooBar : IFooBar, IFoo` the default interface will be `IFooBar` 