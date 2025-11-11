# In This Section


* [Structure Overview](#Structure-Overview)
* [Execution Logic](#The-Execution-State-Machine)


# Structure Overview
StimControl is a [programmatically generated MATLAB app](https://au.mathworks.com/help/matlab/develop-apps-programmatically.html). It uses handle structs and similar data types to manage its connected features: 

* GUI features are managed in ```h```
* connected devices are managed in ```d```
* save paths are managed in ``path```
* general protocol parameters are managed in ```g```
* trial-specific stimulation parameters are managed in ```p```
* the timer that manages experiment execution logic is stored in ```t```
* state machine flags are handled in ```f```

# The Execution State Machine
In the ```Session``` tab, state logic is handled jointly by a timer, ```t```, the dependent variable ```status```, and the flags struct ```f```. 
