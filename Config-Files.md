# Overview
StimControl supports three kinds of config files: 
* component parameters (a json file of all hardware and their configurable parameter values, plus additional parameter files as needed - e.g. DAQ channel configurations)
* component-protocol maps (csv)
* experiment protocols (see [Protocols](Protocols))
They are connected using device ```ProtocolID```s as follows:

![](https://github.com/WhitmireLab/StimControl/blob/main/.wiki_resources/diagrams/config_struct_nolines.png)

Or, to make the connections more explicit: 

![](https://github.com/WhitmireLab/StimControl/blob/main/.wiki_resources/diagrams/config_struct.png)

In essence, the component-protocol map allows for stimuli that require cooperation between multiple devices (most commonly, a device will be configured and sent commands via a PC connection, then GPIO-triggered via a DAQ device). The component config json file