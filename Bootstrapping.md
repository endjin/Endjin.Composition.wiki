The container can be initialized asynchronously in the application start-up code by calling the `ApplicationServiceLocator.InitializeAsync(IContainer container, IBootstrapper bootstrapper)` method and passing in a new instance of `Container` and the relevant bootstrapper.

For each of the supported frameworks, there is a bootstrapper provided for locating the installers:

* .NET 4.0 / .NET 4.5 (not ASP.NET applications) : `DesktopBootstrapper`
* Windows Phone 8 : `Wp8Bootstrapper`
* Windows RT : `WinRTBootstrapper`

This will find all installers in your application and install the services specified into `ApplicationServiceLocator.Container`.

For bootstrapping an ASP.NET MVC4/WebAPI project, include the Endjin.Core.Composition.Web package and the container will be automatically initialized on loading. The package also includes a controller installer which allows for you to use interfaces as constructor parameters on MVC and WebAPI controllers.