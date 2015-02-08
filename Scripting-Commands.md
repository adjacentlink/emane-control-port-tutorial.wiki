EMANE includes the Control Port command script *emanecommand-eel*, which can be used to send Control Port commands at designated time boundaries.

```
# emanecommand-eel -h
Usage: emanecommand-eel [OPTION].. EELINPUTFILE

Specialized EEL generator that can issue Remote Control Port API requests
using the emanesh.EMANEShell python module. This generator will only process
'emanesh' EEL commands and will ignore all others. The EMANE EEL event
generator plugin will safely ignore 'emanesh' commands, allowing you to use a
single EEL scenario file to generate events and commands.

Options:
  -h, --help            show this help message and exit
  --starttime=STARTTIME
                        Specify test start time HH:MM:SS
  --logfile=LOGFILE     Write logs to file

Sample EEL statements:
 0.0 localhost:47000 emanesh set config * phy txpower=1.0
 10.0 localhost:47000 emanesh clear stat * all
 12.0 localhost:47000 emanesh clear table * all
 12.0 localhost:47000 emanesh loglevel 3
 15.0 10.99.0.1:47000 emanesh set config * phy txpower=0
 15.0 10.99.0.2:47000 emanesh set config * phy txpower=0
```

This tutorial includes a sample input file that increases the *txpower* of all nodes to 100mW, 1W and 5W in three 30 second steps:

```
# set all to 100mW
0.0 10.99.0.1:47000 emanesh set config * phy txpower=20
0.0 10.99.0.2:47000 emanesh set config * phy txpower=20
0.0 10.99.0.3:47000 emanesh set config * phy txpower=20
0.0 10.99.0.4:47000 emanesh set config * phy txpower=20
0.0 10.99.0.5:47000 emanesh set config * phy txpower=20
0.0 10.99.0.6:47000 emanesh set config * phy txpower=20
0.0 10.99.0.7:47000 emanesh set config * phy txpower=20
0.0 10.99.0.8:47000 emanesh set config * phy txpower=20
0.0 10.99.0.9:47000 emanesh set config * phy txpower=20
0.0 10.99.0.10:47000 emanesh set config * phy txpower=20

# set all to 1W
30.0 10.99.0.1:47000 emanesh set config * phy txpower=30
30.0 10.99.0.2:47000 emanesh set config * phy txpower=30
30.0 10.99.0.3:47000 emanesh set config * phy txpower=30
30.0 10.99.0.4:47000 emanesh set config * phy txpower=30
30.0 10.99.0.5:47000 emanesh set config * phy txpower=30
30.0 10.99.0.6:47000 emanesh set config * phy txpower=30
30.0 10.99.0.7:47000 emanesh set config * phy txpower=30
30.0 10.99.0.8:47000 emanesh set config * phy txpower=30
30.0 10.99.0.9:47000 emanesh set config * phy txpower=30
30.0 10.99.0.10:47000 emanesh set config * phy txpower=30

# set all to 5W
60.0 10.99.0.1:47000 emanesh set config * phy txpower=37
60.0 10.99.0.2:47000 emanesh set config * phy txpower=37
60.0 10.99.0.3:47000 emanesh set config * phy txpower=37
60.0 10.99.0.4:47000 emanesh set config * phy txpower=37
60.0 10.99.0.5:47000 emanesh set config * phy txpower=37
60.0 10.99.0.6:47000 emanesh set config * phy txpower=37
60.0 10.99.0.7:47000 emanesh set config * phy txpower=37
60.0 10.99.0.8:47000 emanesh set config * phy txpower=37
60.0 10.99.0.9:47000 emanesh set config * phy txpower=37
60.0 10.99.0.10:47000 emanesh set config * phy txpower=37
```
[commands.eel](https://github.com/adjacentlink/emane-control-port-tutorial/blob/develop/examples/commands.eel)

Running `emanecommand-eel` with the above input produces the following output:
```
# emanecommand-eel commands.eel 
13:48:09:192425 emanesh 10.99.0.1:47000  set config * phy txpower=20
13:48:09:193552 nem 1   phy  configuration updated
13:48:09:249685 emanesh 10.99.0.2:47000  set config * phy txpower=20
13:48:09:250472 nem 2   phy  configuration updated
13:48:09:291100 emanesh 10.99.0.3:47000  set config * phy txpower=20
13:48:09:291832 nem 3   phy  configuration updated
13:48:09:328624 emanesh 10.99.0.4:47000  set config * phy txpower=20
13:48:09:329252 nem 4   phy  configuration updated
13:48:09:362036 emanesh 10.99.0.5:47000  set config * phy txpower=20
13:48:09:362710 nem 5   phy  configuration updated
13:48:09:396382 emanesh 10.99.0.6:47000  set config * phy txpower=20
13:48:09:397036 nem 6   phy  configuration updated
13:48:09:429379 emanesh 10.99.0.7:47000  set config * phy txpower=20
13:48:09:430073 nem 7   phy  configuration updated
13:48:09:465361 emanesh 10.99.0.8:47000  set config * phy txpower=20
13:48:09:466218 nem 8   phy  configuration updated
13:48:09:499281 emanesh 10.99.0.9:47000  set config * phy txpower=20
13:48:09:500032 nem 9   phy  configuration updated
13:48:09:534466 emanesh 10.99.0.10:47000  set config * phy txpower=20
13:48:09:535145 nem 10  phy  configuration updated
<<<...additional output - truncated for tutorial...>>>
```