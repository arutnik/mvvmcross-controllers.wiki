The Controllers plugin's purpose is to enable a Model - View - ViewModel - Controller architecture within MvvmCross. It is relatively simple to set up - the basic behavior only requires modification to your project's PCL 'Core' library.

# MVVMC Architecture

MVVMC works like MVVM but with the addition of Controller entities. The controller extracts all of the logic from the view model class, leaving it a simple abstraction of the view consisting of properties and events. This separation has several benefits:

* The ViewModel no longer needs a constructor for dependency injection, this constructor is in the controller now. With a no-argument constructor, the ViewModel an be used in designers on platforms that support it.

* Clean separation of the View Model class and the entity that populates it and manipuates it.
