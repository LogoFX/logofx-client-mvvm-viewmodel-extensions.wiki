There are cases where the view model needs to be created dynamically during the application lifetime.
The view model can be either a presentation view model: screen or conductor, or an object view model. In the latter case there's also an instance of model that should be passed to the view model via its constructor. 
Below is an example of such case using regular collection:

```
private IEnumerable<WiFiObjectViewModel> _wifiNetworks;

public IEnumerable<WiFiObjectViewModel> WiFiNetworks => _wifiNetworks ?? 
(_wifiNetworks = CreateWiFiNetworks());
private IEnumerable<WiFiObjectViewModel> CreateWiFiNetworks()
{
    return _dataService.WiFiNetworks.Select(t => 
         new WiFiObjectViewModel(arg as WiFiNetwork, _innerService));
}

 var mainViewModel = new MainViewModel(_viewModelCreatorService, _dataService, _logService,...);
```

As the application grows these dynamically-created view models can have more and more dependencies and eventually the containing view models will have large constructors just to satisfy dependencies of their children. This usually indicates possible violation of **SRP** and should be treated accordingly. However there are scenarios where these dependencies must be injected and there's no shortcut for leaving them outside. This is where the `ViewModelCreatorService` comes to the rescue:
```
 private WrappingCollection _wifiNetworks;
 public IEnumerable WiFiNetworks => _wifiNetworks ?? (_wifiNetworks = CreateWiFiNetworks());

 private WrappingCollection CreateWiFiNetworks()
 {
     var wc = new WrappingCollection.WithSelection(SelectionMode.ZeroOrOne)
     {
         FactoryMethod = arg => _viewModelCreatorService.CreateViewModel<IWiFiNetwork,
             WiFiObjectViewModel>(arg as IWiFiNetwork)
     };
     wc.AddSource(_dataService.WiFiNetworks);
     return wc;
 }

 var mainViewModel = _viewModelCreatorService.CreateViewModel<MainViewModel>();
```
As you can see in this case there's no external dependency in the containing view model as all dependencies are injected by the container.

IMPORTANT: Resolving dependencies directly from the container is considered an anti-pattern in general and should be avoided in all other cases. Moreover even this approach may fail when there are additional lifetime scopes in the application. In this case there will be need in re-registering the `ViewModelCreatorService` using the newly created scope. 

