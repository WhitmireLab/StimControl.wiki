# Potentially Helpful
## IMAQ Documentation
Try: 
* [Configuring Image Acquisition Properties](https://au.mathworks.com/help/imaq/configuring-image-acquisition-object-properties.html#f7-76006)

## Other Features
Matlab's SelectedSource API is string-based, so it can be difficult to find the commands for the individual camera's API. In the case of Basler cameras, you can find this information on the [Basler product documentation](https://docs.baslerweb.com/line-source). Useful for things like hardware trigger configuration. 


## Basler Yellow Cables
[Documentation](https://docs.baslerweb.com/basler-gp-io-cable-hrs-6p-open-p)
|Wire Colour |Physical pin |USB3 Cameras| GigE Cameras|
|-|-|-|-|
|brown|1|GPIO3|PWR|
|yellow|3|GPIO4|GPIO3|
|white|6|GND|GND|
|green|6|GND|GND|