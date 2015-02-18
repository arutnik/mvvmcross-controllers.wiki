The Controllers plugin's purpose is to enable a Model - View - ViewModel - Controller architecture within MvvmCross. It is relatively simple to set up - the basic behavior only requires modification to your project's PCL 'Core' library.

# MVVMC Architecture

MVVMC works like MVVM but with the addition of Controller entities. The controller extracts all of the logic from the view model class, leaving it a simple abstraction of the view consisting of properties and events. This separation has several benefits:

* The ViewModel no longer needs a constructor for dependency injection, this constructor is in the controller now. With a no-argument constructor, the ViewModel an be used in designers on platforms that support it.

* Clean separation of the View Model class and the entity that populates it and manipuates it.

# Using the Plugin

The following sections explain how to use the plugin.

## Required Steps

1. Add the nuget package to the 'Core' PCL project

2. In the 'Core' project in your MvxApplication subclass, override the CreateDefaultViewModelLocator method to use the BindingViewModelLocator. The ViewModel binder is responsible for creating Controllers for View Models and binding them together. 


        public class App : Cirrious.MvvmCross.ViewModels.MvxApplication
        {
            public override void Initialize()
            {
                CreatableTypes()
                    .EndingWith("Service")
                    .AsInterfaces()
                    .RegisterAsLazySingleton();
				
                RegisterAppStart<ViewModels.FirstViewModel>();
            }

            protected override MvvmCross.ViewModels.IMvxViewModelLocator CreateDefaultViewModelLocator()
            {
                var defaultLocator = base.CreateDefaultViewModelLocator();
            
                var binder = new ViewModelBinder(CreatableTypes);

                // register default view model binder
                Mvx.RegisterSingleton<IViewModelBinder>(binder);

                return new BindingViewModelLocator(defaultLocator, binder);
            }
        }

3. ViewModels must extend ControllerViewModelBase or implement IControllerAware This is so that a hard reference to controller objects is established.

         public class FirstViewModel : ControllerViewModelBase
         {
         //....
         }

4. Add Controllers to the 'Core' project. Controllers, like ViewModels, follow a naming convention. IF a ViewModel's full name is SampleApp.Core.ViewModels.FirstViewModel then the Controller's full name should be SampleApp.Core.Controllers.FirstController.

         public class FirstController : MvxController<FirstViewModel>
         {
         //....
         }

5. When the app runs now and a ViewModel is requested, the Controller will be created, initialized and bound to the view model. To enable additional functionalities of the Controller, see the next section.

## Enabling optional functionality

The plugin contains hooks to allow disposal, activation/deactivation and save/reload state methods on Controllers. To enable these features, modifications must be made in the platform-specific app projects.

### Enabling disposal of Controllers

Controllers are inherently disposable. If the controller needs to clean up unmanaged resources or services it can override the Dispose(bool) method. To ensure the dispose method is called, you need to add code in the View layer of the application to call dispose on a controller once its view is closing. An example of how this works in a Windows Store app is below:

### Enabling Save / Reload state

Controllers can use the Save/Reload state functionality built into MvvmCross. If you add the Save/Reload methods to the controller, all you have to add is methods to call SaveState in the view layer. 

### Enabling Activate / Deactivate

Controllers have virtual methods to react to Activate and Deactivate methods on the view. There is an enum parameter supplied that gives information about why the event is happening. Whether these methods are called on suspend/resume is up to you. There are helper methods that make calling the methods easy, these would be called from the view layer.

### Windows Store Example of Optional calls

The following view base class shows on Windows Store how to add all of the optional functionality:

        using Cirrious.MvvmCross.Plugins.Controllers;

        public class StorePageBase : MvxWindowsPage
        {
            protected override void OnNavigatedTo(NavigationEventArgs e)
            {
                base.OnNavigatedTo(e);
                // Try activate the viewModel/controller
                var navigationKind = GetActivateEvent(e.NavigationMode);
                ViewModel.ActivateAttachedController(navigationKind);
            }

            private ActivateEvent GetActivateEvent(NavigationMode mode)
            {
                if (mode == NavigationMode.Forward) return ActivateEvent.Forward;
                if (mode == NavigationMode.Back) return ActivateEvent.Backwards;
                if (mode == NavigationMode.Refresh) return ActivateEvent.Refresh;

                return ActivateEvent.Default;
            }

            protected override void OnNavigatedFrom(NavigationEventArgs e)
            {
                base.OnNavigatedFrom(e);

                var deactivateEvent = GetDeactivateEvent(e.NavigationMode);
                //TODO: Determine if app is suspending and use the right event.

                // Try save existing state
                if (ViewModel != null)
                {
                    IMvxBundle saveStateBundle = ViewModel.GetAttachedControllerSavedState();
                    if (saveStateBundle != null)
                    {
                        //Call mvx method to save controller's state.
                        //It gets restored during controller binding.
                        SaveStateBundle(e, saveStateBundle);
                    }
                }

                // Deactivate viewmodel/controller
                ViewModel.DeactivateAttachedController(deactivateEvent);

            
                //If you are not suspending, you should dispose the controller
                ViewModel.DisposeAttachedController();
            }

            private DeactivateEvent GetDeactivateEvent(NavigationMode mode)
            {
                if (mode == NavigationMode.Back) return DeactivateEvent.Back;
                if (mode == NavigationMode.Forward) return DeactivateEvent.Forward;

                return DeactivateEvent.Default;
            }
        }

## Controller life cycle

Assuming all optional steps have been followed, the order of methods that would be called on it are as follows:

1. Constructor

2. Init with navigation arguments

3. Reload State

4. OnInitialize method

5. Activate

6. Deactivate

7. Disposal

## Notes and Tips

* Not every type of View Model needs a Controller. If the view model type does not implement IControllerAware the binder will ignore it

* All lifecycle methods of the View Model will still be called on the View Model by MvvmCross if you need to.
 