The user interface (UI) of a modular application is composed from loosely coupled visual components that are typically contained in the Prism modules. To compose the UI an architecture is needed to create the layout composed of loosely coupled visual elements generated at run time. For this the Prism library provides the so called Regions and the RegionManager.

A **Region** is a class that implements the _IRegion_ interface. The term region represents a container that can hold dynamic data that is presented in a UI. A region allows the Prism Library to place dynamic content contained in modules in predefined placeholders in a UI container. Regions can hold any type of UI content. A module can contain UI content presented as a user control, a data type that is associated with a data template, a custom control, or any combination of these. This lets you define the appearance for the UI areas and then have modules place content in these predetermined areas. 

A region can contain zero or more items. Depending on the type of host control the region is managing, one or more of the items could be visible. For example, a ContentControl can display only a single object. However, the region in which it is located can contain many items, and an ItemsControl can display multiple items. This allows each item in the region to be visible in the UI.

The **RegionManager** class is responsible for creating and maintaining a collection of regions for the host controls. The RegionManager uses a control-specific adapter that associates a new region with the host control. The following illustration shows the relationship between the region, control, and adapter set up by the **RegionManager**. Here you can see the relationships (picture taken from here: [https://msdn.microsoft.com/en-us/library/ff921098(v=pandp.40).aspx#sec11](https://msdn.microsoft.com/en-us/library/ff921098(v=pandp.40).aspx#sec11))

![Region, control, and adapter relationship](http://csharp-blog.de/wp-content/uploads/2015/09/PrismMahAppsSample_07.png)

To expose a UI control as a region, it must have a **RegionAdapter**. Region adapters are responsible for creating a region and associating it with the control. This allows you to use the _IRegion_ interface to manage the UI control contents in a consistent way. Each region adapter adapts a specific type of UI control. The Prism Library provides the following three region adapters out-of-the-box:

* **ContentControlRegionAdapter** - this adapter adapts controls of type System.Windows.Controls.ContentControl and derived classes.
* **SelectorRegionAdapter** - this adapter adapts controls derived from the class System.Windows.Controls.Primitives.Selector, such as the System.Windows.Controls.TabControl control.
* **ItemsControlRegionAdapter** - this adapter adapts controls of type System.Windows.Controls.ItemsControl and derived classes.

More information on this topic can be found here: [https://msdn.microsoft.com/en-us/library/ff921098(v=pandp.40).aspx](https://msdn.microsoft.com/en-us/library/ff921098(v=pandp.40).aspx)

So now enough of the the theory let's have a look at the sample application. In the sample application the following regions exists:

![MainDialog with regions](http://csharp-blog.de/wp-content/uploads/2015/10/VersatileMediaManager_02.png)

## Definition of Regions

The **RegionManager** can create regions in code or in XAML. The **RegionManager.RegionName** attached property is used to create a region in XAML by applying the attached property to the host control. In the sample application we use both methods. Here's the XAML-Code of the MainWindow:

```xaml
<metro:MetroWindow x:Class="VersatileMediaManager.Shell.Views.MainWindow"
                   xmlns:infConstants="clr-namespace:VersatileMediaManager.Infrastructure.Constants;assembly=VersatileMediaManager.Infrastructure"
                   ...>

    <!-- LeftWindow Commands -->
    <metro:MetroWindow.LeftWindowCommands>
        <metro:WindowCommands x:Name="leftWindowCommandsRegion" />
    </metro:MetroWindow.LeftWindowCommands>

    <!-- RightWindow Commands -->
    <metro:MetroWindow.RightWindowCommands>
        <metro:WindowCommands x:Name="rightWindowCommandsRegion" />
    </metro:MetroWindow.RightWindowCommands>

    <!-- Flyouts -->
    <metro:MetroWindow.Flyouts>
        <metro:FlyoutsControl x:Name="flyoutsControlRegion" />
    </metro:MetroWindow.Flyouts>

    <metro:MetroContentControl>

        <Grid>

            <Grid.RowDefinitions>
                <RowDefinition Height="Auto" />
                <RowDefinition Height="*" />
                <RowDefinition Height="Auto" />
            </Grid.RowDefinitions>

            ...

            <!-- Main-Region -->
            <ItemsControl Grid.Row="1" prism:RegionManager.RegionName="{x:Static infConstants:RegionNames.MainRegion}"/>

            ...

        </Grid>

    </metro:MetroContentControl>  

</metro:MetroWindow>
```

### XAML-Declaration of Regions

As you can see the _**MainRegion**_ is  directly defined in the XAML-Code (using the attached property _RegionManager.RegionName_). The names for the several regions are defined in a static class called RegionNames:

```xaml
<!-- Main-Region -->
<ItemsControl Grid.Row="1" prism:RegionManager.RegionName="{x:Static infConstants:RegionNames.MainRegion}"/>
```

Static class with region names:

```c#
namespace VersatileMediaManager.Infrastructure.Constants
{
    public static class RegionNames
    {
        public static string MainRegion = "MainRegion";
        public static string FlyoutRegion = "FlyoutRegion";
        public static string LeftWindowCommandsRegion = "LeftWindowCommandsRegion";
        public static string RightWindowCommandsRegion = "RightWindowCommandsRegion";

        public static string DialogPopupRegion = "DialogPopupRegion";
    }
}
```

### CodeBehind-Declaration of Regions

The Flyout- and the Toolbar-Regions (FlyoutRegion, LeftWindowCommandsRegion and RightWindowCommandsRegion) have to be declared in the CodeBehind. Reason: The _RegionManager.RegionName_ attached property XAML-Declaration doesn't work for this scenario because these objects declarated outside the logical tree (so these objects are not part of the logical tree, hence the parent that has the region manager to use (the Window) cannot be found using LogicalTreeHelper.FindParent). Therefore the _RegionManager_ is never found and cannot be assigned automatically by Prism. This means we have to handle this ourselves (many thanks to Brian Lagunas for pointing this out):

```c#
using MahApps.Metro.Controls;
using Prism.Regions;
using VersatileMediaManager.Infrastructure.Constants;
using System.Windows;

namespace VersatileMediaManager.Shell.Views
{
    /// <summary>
    /// Interaktionslogik für MainWindow.xaml
    /// </summary>
    public partial class MainWindow : MetroWindow
    {
        public MainWindow(IRegionManager regionManager)
        {
            InitializeComponent();

            // The RegionManager.RegionName attached property XAML-Declaration doesn't work for this scenario (object declarated outside the logical tree)
            // theses objects are not part of the logical tree, hence the parent that has the region manager to use (the Window) cannot be found using LogicalTreeHelper.FindParent 
            // therefore the regionManager is never found and cannot be assigned automatically by Prism.  This means we have to handle this ourselves
            if (regionManager != null)
            {
                SetRegionManager(regionManager, this.leftWindowCommandsRegion, RegionNames.LeftWindowCommandsRegion);
                SetRegionManager(regionManager, this.rightWindowCommandsRegion, RegionNames.RightWindowCommandsRegion);
                SetRegionManager(regionManager, this.flyoutsControlRegion, RegionNames.FlyoutRegion);
            }
        }

        void SetRegionManager(IRegionManager regionManager, DependencyObject regionTarget, string regionName)
        {
            RegionManager.SetRegionName(regionTarget, regionName);
            RegionManager.SetRegionManager(regionTarget, regionManager);
        }
    }
}
```
All defined regions use an ItemsControl as host so there is no need for custom RegionAdapters because Prism delivers a RegionAdapter for the ItemsControl out-of-the-box. 

## Registration of Views

So now it's time to register some views with the created regions and therefore the RegionManager provides the _**RegisterViewWithRegion**_ method:

```c#
// Register views
var regionManager = this.Container.Resolve<IRegionManager>();
if (regionManager != null)
{
	// Add right windows commands
	regionManager.RegisterViewWithRegion(RegionNames.RightWindowCommandsRegion, typeof(RightTitlebarCommands));
	// Add flyouts
	regionManager.RegisterViewWithRegion(RegionNames.FlyoutRegion, typeof(ShellSettingsFlyout));
	// Add tiles to MainRegion
	regionManager.RegisterViewWithRegion(RegionNames.MainRegion, typeof(HomeTiles));
}
```

In this example three views are registered. 

1. The View with the Settings-Button in the RightWindowCommandsRegion (top right corner)
2. The flyout with the settings on the right side (FlyoutRegion)
3. A region with the settings tile in the MainRegion

## Flyouts

In the FlyoutRegion you can define any number of flyouts and to identify these flyouts they need to implement the Interface _IFlyoutView_:

```c#
namespace VersatileMediaManager.Infrastructure.Interfaces
{
    public interface IFlyoutView
    {
        string FlyoutName { get; }
    }
}
```

This Interface contains only one property with the name of the Flyout. To open the flyout you can do the following:

```c#
public void ShowFlyout(string flyoutName)
{
	var region = _regionManager.Regions[RegionNames.FlyoutRegion];

	if (region != null)
	{
		var flyout = region.Views.Where(v => v is IFlyoutView && ((IFlyoutView)v).FlyoutName.Equals(flyoutName)).FirstOrDefault() as Flyout;

		if (flyout != null)
		{
			flyout.IsOpen = !flyout.IsOpen;
		}
	}
}
```

### FlyoutService

To make the behavior for opening flyouts globally available there is a FlyoutService (again a big thanks to Brian Lagunas for this ;-)). This service provides a command to open a specific flyout (the command expects the flyout name as parameter):

```c#
public class FlyoutService : IFlyoutService
{
	IRegionManager _regionManager;

	public ICommand ShowFlyoutCommand { get; private set; }

	public FlyoutService(IRegionManager regionManager, IApplicationCommands applicationCommands)
	{
		_regionManager = regionManager;

		ShowFlyoutCommand = new DelegateCommand<string>(ShowFlyout, CanShowFlyout);
		applicationCommands.ShowFlyoutCommand.RegisterCommand(ShowFlyoutCommand);
	}

	public void ShowFlyout(string flyoutName)
	{
		var region = _regionManager.Regions[RegionNames.FlyoutRegion];

		if (region != null)
		{
			var flyout = region.Views.Where(v => v is IFlyoutView && ((IFlyoutView)v).FlyoutName.Equals(flyoutName)).FirstOrDefault() as Flyout;

			if (flyout != null)
			{
				flyout.IsOpen = !flyout.IsOpen;
			}
		}
	}

	public bool CanShowFlyout(string flyoutName)
	{
		return true;
	}
}
```

This command is then registered in a static class with globally available commands named ApplicationCommands (located in the PrismMahAppsSample.Infrastructure project).

```c#
using Prism.Commands;

namespace VersatileMediaManager.Infrastructure
{
    public static class ApplicationCommands
    {
        public static CompositeCommand ShowFlyoutCommand = new CompositeCommand();
    }

    public interface IApplicationCommands
    {
        CompositeCommand ShowFlyoutCommand { get; }
    }

    public class ApplicationCommandsProxy : IApplicationCommands
    {
        public CompositeCommand ShowFlyoutCommand
        {
            get { return ApplicationCommands.ShowFlyoutCommand; }
        }
    }
}
```

Now you can bind this command to a user control. The following code example shows how to bind this command to a button:

```xaml
...
xmlns:inf="clr-namespace:VersatileMediaManager.Infrastructure;assembly=VersatileMediaManager.Infrastructure"
...
<Button Command="{x:Static inf:ApplicationCommands.ShowFlyoutCommand}"
		CommandParameter="{x:Static constants:FlyoutNames.ShellSettingsFlyout}">
```

or a tile

```xaml
<metro:Tile Title="{lex:Loc ShellSettings}" 
                    HorizontalAlignment="Left"
                    VerticalAlignment="Top"
                    Command="{x:Static inf:ApplicationCommands.ShowFlyoutCommand}"
                    CommandParameter="{x:Static constants:FlyoutNames.ShellSettingsFlyout}"
                    TiltFactor="1"                    
                    Width="120" 
                    Height="100" />
```

The names of the flyouts are also defined in a static class located in the VersatileMediaManager.Infrastructure project (like the names of the regions).