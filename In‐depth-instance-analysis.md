# There are 4 instances shipped in this repository all serving a crucial role.

## `catcher.vmf`
This instance is used to catch the electricity from the gel generating an output.
It has two outputs: `PowerOn`, `PowerOff` which get turned respectively when the connected gel turns on/off.

Inside it contains a logic_branch which is the key component that gets recognized by the gel script. You can disect the instance to see how it works. Mainly it fires `AppendCatcher(caller)` to the script entity to signalize that it is a catcher for the gel script. From now on it's getting tracked by the script and its value changes with the outputs.\
All other stuff is needed for visuals (like the model) or instance I/O.
_________________________________
## `emitter.vmf`
Functions pretty much identical to the catcher but it excites the gel.
- Two inputs: `PowerOn`, `PowerOff`, which respectively turn the emitter on/off.
- One instance variable - start disabled (default 1 - start off). 

Inside it also contains a logic_branch that is appended to the script by `AppendEmitter(caller)`. If you are doing a custom emitter instance, remember to fire the Test inputs (`SetValueTest`), to make the branch fire an output to the script to communicate that it changed its state (outputs are automatically managed to script once `AppendEmitter` is called).
_________________________________
## `main.vmf`
Place it in void. It serves the purpose of having the logic this script needs. You shouldn't need to modify this (unless you are modifying the script itself in a specific way that requires this).\
Besides that it also has a gel bomb launcher built-in used for development needs. You can fire these functions (for example from a game_ui) to use it:
![image](https://github.com/TheEnderek0/Conduction-Gel/assets/67070613/06f2b2a9-e1e9-42fa-b7b4-2adf38ac37e8)
[ True is for placing gel, False for cleansing ]
### Developer mode needs to be set to at least 1 for the bomb launcher to work!
_________________________________
## `trigger.vmf`
It's a simple trigger instance containing one 128x128x128 trigger setup to fire when a `prop_paint_bomb` touches it.
It has one instance variable `type` that's used to determine which gel spawns here, conduction or cleansing.
    - `true` for conduction,
    - `false` for cleansing.

It fires `TrackEntity(activator,$type)` to the script.