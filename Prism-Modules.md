Prism provides support for modular application development and for run-time module management within your application. A modular application is an application that is divided into a set of loosely coupled functional units (named modules) that can be integrated into a larger application. A client module encapsulates a portion of the application's overall functionality and typically represents a set of related concerns. It can include a collection of related components, such as application features, including user interface and business logic, or pieces of application infrastructure, such as application-level services for logging or authenticating users. Modules are independent of one another but can communicate with each other in a loosely coupled fashion. Using a modular application design makes it easier for you to develop, test, deploy, and maintain your application. You can find more information here: [https://msdn.microsoft.com/en-us/library/gg405479(v=pandp.40).aspx](https://msdn.microsoft.com/en-us/library/gg405479(v=pandp.40).aspx)

Within this application I have split every module into two parts:

* the module itself, for example VersatileMediaManager.ConnectionManagement 
* and additionaly a project with all common parts for this module (naming of this Project: ModuleName.Contracts like VersatileMediaManager.ConnectionManagement.Contracts)

In the module itself you will find all the business logic (for example methods for the Connection Management or methods for the library Management of a Kodi player) and in the appropriate contracts project all the common parts are located (for example the model classes, Events or Interfaces). These common parts can later be used by the other modules. So you have something similar like this:

![Prism-Module in the solution explorer](http://csharp-blog.de/wp-content/uploads/2015/10/VersatileMediaManager_07.png)

## Creating a module

To create a new module, we first create a new project. This project is a normal class library:

![http://csharp-blog.de/wp-content/uploads/2015/09/PrismMahAppsSample_11.png](http://csharp-blog.de/wp-content/uploads/2015/09/PrismMahAppsSample_11.png)

That's all and now we can implement our module.

## Implementing a module

Each module has a central class that is responsible for initializing the module and integrating its functionality into the application. That class implements the _**IModule**_ interface. This interface is defined as follows:

```c#
public interface IModule
{
    void Initialize();
}
```

As you can see the _**IModule**_ interface has a single method, named Initialize, within which you can implement whatever logic is required to initialize and integrate the module's functionality into the application. Depending on the purpose of the module, it can register views into composite user interfaces, make additional services available to the application or extend the application's functionality. Because you often want to access the DI-Container or the Region Manager during the initialisation process I have created an appropriate base class.

```c#
using Microsoft.Practices.Unity;
using Prism.Modularity;
using Prism.Regions;

namespace VersatileMediaManager.Infrastructure.Base
{
    public abstract class PrismBaseModule : IModule
    {
        #region Ctor

        /// <summary>
        /// Ctor
        /// </summary>
        /// <param name="unityContainer">The Unity container.</param>
        /// <param name="regionManager">The region manager.</param>
        public PrismBaseModule(IUnityContainer unityContainer, IRegionManager regionManager)
        {
            UnityContainer = unityContainer;
            RegionManager = regionManager;
        }

        #endregion Ctor

        #region Interface IModule

        /// <summary>
        /// Initialize module
        /// </summary>
        public virtual void Initialize()
        {

        }

        #endregion Interface IModule

        #region Properties

        /// <summary>
        /// The Unity container
        /// </summary>
        public IUnityContainer UnityContainer { get; private set; }

        /// <summary>
        /// The region manager
        /// </summary>
        public IRegionManager RegionManager { get; private set; }

        #endregion Properties
    }
}
```

The following code shows the implementation of a module:

```c#
public class ModuleA : PrismBaseModule
{
	/// <summary>
	/// Ctor
	/// </summary>
	/// <param name="unityContainer">The Unity container.</param>
	/// <param name="regionManager">The region manager.</param>
	public ModuleA(IUnityContainer unityContainer, IRegionManager regionManager) :
		base(unityContainer, regionManager)
	{
		// Titlebar
		regionManager.RegisterViewWithRegion(RegionNames.RightWindowCommandsRegion, typeof(RightTitlebarCommands));

		// Flyouts
		regionManager.RegisterViewWithRegion(RegionNames.FlyoutRegion, typeof(C1Flyout));
		regionManager.RegisterViewWithRegion(RegionNames.FlyoutRegion, typeof(C2Flyout));

		// Tiles
		regionManager.RegisterViewWithRegion(RegionNames.MainRegion, typeof(HomeTiles));
	}
}
```

Within this module some views are registered (the views are assigned to the created regions). Depending on the purpose of the module, it would be also possible to make additional services, styles or some other functionality available to the application.

## Registering a module

Here you have different possibilities to register the modules. Modules can be registered in the following ways:

* **Directly in code** - Modules can be directly registered in the module catalog in the application code. Using this approach, you can use conditional logic to determine which module should be included in your application. Modules added in code are referenced by the application instead of being loaded at run time. 
* **Using configuration** - Prism can register modules with the module catalog by loading a configuration file. Declaring the modules in configuration allows the modules to be loaded and initialized independent of the application.
* **Using directory inspection** - a directory can be specified and inspected to load assemblies in the directory and discover modules. 

Here you will find more information about this topic: [https://msdn.microsoft.com/en-us/library/ff921068(v=pandp.40).aspx](https://msdn.microsoft.com/en-us/library/ff921068(v=pandp.40).aspx)

In application the first approach (directly in code) is used. The modules of the application are initialized in the _**InitializeMethods**_ method within the bootstrapper class:

```c#
/// <summary>
/// Initialize modules
/// </summary>
protected override void InitializeModules()
{
    base.InitializeModules();

    // Show SplashScreen
    this.ShowSplashScreen();

    // Connection-Management
    Container.Resolve<IEventAggregator>().GetEvent<SplashScreenStatusMessageUpdateEvent>().Publish("Connection module ...");
    IModule connectionModule = Container.Resolve<VersatileMediaManager.ConnectionManagement.ConnectionManagementModule>();
    connectionModule.Initialize();

    // Media Information
    Container.Resolve<IEventAggregator>().GetEvent<SplashScreenStatusMessageUpdateEvent>().Publish("Media-Information module ...");
    IModule mediaInformationModule = Container.Resolve<VersatileMediaManager.MediaInformation.MediaInformationModule>();
    mediaInformationModule.Initialize();

    // Kodi Library-Management
    Container.Resolve<IEventAggregator>().GetEvent<SplashScreenStatusMessageUpdateEvent>().Publish("Kodi-Management module ...");
    IModule libraryManagementModule = Container.Resolve<VersatileMediaManager.KodiManagement.KodiManagementModule>();
    libraryManagementModule.Initialize();

    // PVR-Management
    Container.Resolve<IEventAggregator>().GetEvent<SplashScreenStatusMessageUpdateEvent>().Publish("PVR-Management module ...");
    IModule pvrManagementModule = Container.Resolve<VersatileMediaManager.PvrManagement.PvrManagementModule>();
    pvrManagementModule.Initialize();

    // Local media management
    Container.Resolve<IEventAggregator>().GetEvent<SplashScreenStatusMessageUpdateEvent>().Publish("Local-Media-Management module ...");
    IModule localMediaManagementModule = Container.Resolve<VersatileMediaManager.LocalMediaManagement.LocalMediaManagementModule>();
    localMediaManagementModule.Initialize();

    // Help and Info
    Container.Resolve<IEventAggregator>().GetEvent<SplashScreenStatusMessageUpdateEvent>().Publish("Help and Info module ...");
    IModule helpAndInforModule = Container.Resolve<VersatileMediaManager.HelpAndInfo.HelpAndInfoModule>();
    helpAndInforModule.Initialize();

    // Udpate Status-Bar
    string localizedMessage = Container.Resolve<ILocalizerService>(ServiceNames.LocalizerService).GetLocalizedString("VersatileMediaManager.Shell:Resources:ShellReadyStatusBarMessage");
    Container.Resolve<IEventAggregator>().GetEvent<UpdateStatusBarMessageEvent>().Publish(localizedMessage);

    // Show MainWindow
    Application.Current.MainWindow.Show();
}
```

So you're done with the creation of the module and the main window should be dynamically expanded by the modules.