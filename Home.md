The Controllers plugin's purpose is to enable a Model - View - ViewModel - Controller architecture within MvvmCross. It is relatively simple to set up - the basic behavior only requires modification to your project's PCL 'Core' library.

# MVVMC Architecture

MVVMC works like MVVM but with the addition of Controller entities. The controller extracts all of the logic from the view model class, leaving it a simple abstraction of the view consisting of properties and events. This separation has several benefits:

* The ViewModel no longer needs a constructor for dependency injection, this constructor is in the controller now. With a no-argument constructor, the ViewModel an be used in designers on platforms that support it.

* Clean separation of the View Model class and the entity that populates it and manipuates it.

# Using the Plugin

Using the plugin is divided into required steps, optional steps and notes on Controller life cycle.

## Required Steps

1. Add the nuget package to the 'Core' PCL project

2. In the 'Core' project in your MvxApplication subclass, override the GetDefaultViewModelLocator method to use the BindingViewModelLocator. The ViewModel binder is responsible for creating Controllers for View Models and binding them together. 

//Code example here

3. ViewModels must extend ControllerViewModel??? or implement IControllerAware??? This is so that a hard reference to controller objects is established.

///

4. Add Controllers to the 'Core' project. Controllers, like ViewModels, follow a naming convention. IF a ViewModel's full name is SampleApp.Core.ViewModels.FirstViewModel then the Controller's full name should be SampleApp.Core.Controllers.FirstController.