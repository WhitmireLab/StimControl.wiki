# Welcome to the StimControl wiki!

# StimControl Idiosyncracies
This project is in active development. It works, but please use kid gloves when handling. Read the following before using the program, or you might run into unexpected behaviour and crashes:
* if you want to do single runs of the same trial twice, you will need to click away from and then back to the trial using the arrows.
* if you run into an error during the first protocol loading of a session, you will need to restart StimControl or DAQ channels will not be initialised
* if the timer crashes, you will need to restart StimControl
* to run StimControl alongside additional programs that communicate to various devices, launch StimControl first, then deactivate any detected devices you want to interface with elsewhere
* Lots of session config happens in config files. You will need to restart StimControl to see these changes take place.
* If you make changes to a protocol file while it's loaded, you will need to re-load it (unload by deleting the entry in the protocol field then reload) for StimControl to notice any changes.