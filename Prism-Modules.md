Prism provides support for modular application development and for run-time module management within your application. A modular application is an application that is divided into a set of loosely coupled functional units (named modules) that can be integrated into a larger application. A client module encapsulates a portion of the application's overall functionality and typically represents a set of related concerns. It can include a collection of related components, such as application features, including user interface and business logic, or pieces of application infrastructure, such as application-level services for logging or authenticating users. Modules are independent of one another but can communicate with each other in a loosely coupled fashion. Using a modular application design makes it easier for you to develop, test, deploy, and maintain your application. You can find more information here: [https://msdn.microsoft.com/en-us/library/gg405479(v=pandp.40).aspx](https://msdn.microsoft.com/en-us/library/gg405479(v=pandp.40).aspx)

Within this application I have split every module into two parts:

* the module itself, for example VersatileMediaManager.ConnectionManagement 
* and additionaly a project with all common parts for this module (naming of this Project: ModuleName.Contracts like VersatileMediaManager.ConnectionManagement.Contracts)

In the module itself you will find all the business logic (for example methods for the Connection Management or methods for the library Management of a Kodi player) and in the appropriate contracts project all the common parts are located (for example the model classes, Events or Interfaces). These common parts can later be used by the other modules. So you have something similar like this:

![Prism-Module in the solution explorer](http://csharp-blog.de/wp-content/uploads/2015/10/VersatileMediaManager_07.png)
