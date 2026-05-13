# What Can Be Configured
* Session Parameters - from component parameters (changes various attributes for each device) and through the GUI Setup tab
* Component parameters: additional hardware parameters not saved in the session parameters (e.g. [DAQ channel config](DAQs) - under the hood, these are treated as auxiliary data, and can't be represented by a ComponentProperty). For DAQs, this includes channel preview visibility.
* Experiment parameters - from protocols. See [Protocols](Protocols)

If you want to edit them manually (should only be required for DAQ channels), config files can be found in StimControl/config.