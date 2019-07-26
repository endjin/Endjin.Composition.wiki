The following base classes are included for installing services into the container. [Wiki local](https://github.com/endjin/Endjin.Composition.wiki.git)All services are registered as transient by default but you can explicitly specify using the `[Transient]` and `[Singleton]` attributes on the type.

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


***



### *Default Interface

The default interface is the interface which follows the naming convention of `I` + service name.

For example, with the type `FooBar : IFooBar, IFoo` the default interface will be `IFooBar` 