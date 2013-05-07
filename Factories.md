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
