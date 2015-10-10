# Project structure #

The project is structured as follows:

![General project structure](http://csharp-blog.de/wp-content/uploads/2015/10/VersatileMediaManager_05.png)

At the top level there are the following solution Folders:

* **Base** - this folder contains all the base classes
* **Infrastructure** - in this folder you will find some general Projects which can potentially be used by each module (for example logging, communication, global styles, ...)
* **Modules** - in this folder you will find all the Prism-Modules
* **Shell** - this folder contains the main Project with the main window 

## Prism-Modules

I have split every module into two parts

* the module itself, for example _VersatileMediaManager.ConnectionManagement_
* and additionaly a project with all common parts for this module (naming of this Project: ModuleName._**Contracts**_ like _VersatileMediaManager.ConnectionManagement.Contracts_)

In the module itself you will find all the business logic (for example methods for the Connection Management or methods for the library Management of a Kodi player) and in the appropriate contracts project all the common parts are located (for example the model classes, Events or Interfaces). These common parts can later be used by the other modules.

### Connection-Management

### Kodi-Management

### PVR-Management

### LocalMedia-Management

### Media-Information

### Help and Info


