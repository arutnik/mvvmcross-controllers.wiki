The Controllers plugin's purpose is to enable a Model - View - ViewModel - Controller architecture within MvvmCross. It is relatively simple to set up - the basic behavior only requires modification to your project's PCL 'Core' library.

# MVVMC Architecture

MVVMC works like MVVM but with the addition of Controller entities. The controller extracts all of the logic from the view model class, leaving it a simple abstraction of the view consisting of properties and events. This separation has several benefits:

* The ViewModel no longer needs a constructor for dependency injection, this constructor is in the controller now. With a no-argument constructor, the ViewModel an be used in designers on platforms that support it.

* Clean separation of the View Model class and the entity that populates it and manipuates it.

# Using the Plugin

The following sections explain how to use the plugin.

## Required Steps

1. Add the nuget package to the 'Core' PCL project

2. In the 'Core' project in your MvxApplication subclass, override the GetDefaultViewModelLocator method to use the BindingViewModelLocator. The ViewModel binder is responsible for creating Controllers for View Models and binding them together. 

//Code example here

3. ViewModels must extend ControllerViewModel??? or implement IControllerAware??? This is so that a hard reference to controller objects is established.

///

4. Add Controllers to the 'Core' project. Controllers, like ViewModels, follow a naming convention. IF a ViewModel's full name is SampleApp.Core.ViewModels.FirstViewModel then the Controller's full name should be SampleApp.Core.Controllers.FirstController.

5. When the app runs now and a ViewModel is requested, the Controller will be created, initialized and bound to the view model. To enable additional functionalities of the Controller, see the next section.

## Enabling optional functionality

The plugin contains hooks to allow disposal, activation/deactivation and save/reload state methods on Controllers. To enable these features, modifications must be made in the platform-specific app projects.

### Enabling disposal of Controllers

Controllers are inherently disposable. If the controller needs to clean up unmanaged resources or services it can override the Dispose(bool) method. To ensure the dispose method is called, you need to add code in the View layer of the application to call dispose on a controller once its view is closing. An example of how this works in a Windows Store app is below:

### Enabling Save / Reload state

Controllers can use the Save/Reload state functionality built into MvvmCross. If you add the Save/Reload methods to the controller, all you have to add is methods to call SaveState in the view layer. An example of how this works in a Windows Store app is below:

### Enabling Activate / Deactivate

TODO

## Controller life cycle

Assuming all optional steps have been followed, the order of methods that would be called on it are as follows:

1. Constructor

2. Reload State

3. Init with navigation arguments

4. OnInitialize method

5. Activate

6. Deactivate

7. Disposal

## Notes and Tips

* Not every type of View Model needs a Controller. If the view model type does not implement IControllerAware the binder will ignore it

* All lifecycle methods of the View Model will still be called on the View Model by MvvmCross if you need to. But this is not recommended due to separation of concerns.

* 
 