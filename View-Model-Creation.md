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
         new WiFiObjectViewModel(arg as WiFiNetwork));
}
```