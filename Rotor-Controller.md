[This page](https://github.com/gut-space/svarog/wiki/spx-02-rotor) discusses how to control the SPX-02 rotor. Now we need software that will take advantage of this. It's possible to do it with gpredict, but it's graphical and requires heavy dependencies (GTK).

Here's a proposed design for the OrbTracker

## Requirements

* The tool must be command-line.
* The tool must take minimal parameters: AOS, LOS, TLE. The remaining parameters (IP address, port of the rotcltd, rotor limits, in the future also rotor conflicts) should be stored in a config file that's shared between all executions.
* The tool will send commands to `rotctld`, which will perform the actual rotation operations.

## Design

If started before AOS, the tool will sleep till shortly before AOS, so there is time to move the antenna to the direction expected at AOS.

After AOS, it will be doing the following things in loop until exit conditions are met:
  - move rotor to the position in the middle of interval
  - read rotor position
  - wait for interval

Exit criteria are (whichever comes first):
  - LOS time reached
  - altitude below min_elevation
  - the next rotor movement would move it into conflict area
  - the next rotor movement would move it past the limits

During the operation, 4 entries are written to a CSV file:
  - time
  - calculated sat position
  - rotor position after each command
  - actual rotor position read from the rotor

After the exit criteria are met, the software waits till LOS, moves antenna to parking position and quits. The reason for this wait is that we want to keep the antenna roughly pointed in the right direction, even if we can't track the sat anymore.

The predictions will use code similar to what is done in `_calculate_series` in [tle_diagrams.py](https://github.com/gut-space/svarog/blob/master/server/app/tle_diagrams.py).

## Open questions

**Q1**: should this be part of Svarog repo or separate? (Tomek: I'm slightly leaning towards separate, but I'm also ok with using svarog repo, Slawek: I think that we should use the separate repo as a rotor is optional).

**Q2**: How should the TLE data be handled?

OPTION 1:
* ~~TLE parameters are specified from the command line. Pro: no initial setup required. Con: more complicated usage.~~

OPTION 2:
* ~~sat name is specified from the command line, the TLE parameters are stored in a catalog file that has many TLE data. This approach is slightly more complex in the sense that it requires some prior setup, but is much easier to use after the initial setup is done. Also, we can use [existing mechanism](https://github.com/gut-space/svarog/blob/master/station/orbitdb.py) for updating the catalog.~~

OPTION 3:
* We should use TLE. The rotor controller is hardware-related, which means that it is hard to test. It should be as simple as possible. Downloading orbital data from the network may complicate debugging. But I understand that a tool with the functionality: "set the rotor to satellite specified by name and track to LOS" will be nice. I think that it may be an add-on to the core control code implemented as part of station CLI or a separate script.
* There should be two components:
  - Core. It accepts AOS, LOS, TLE (+ rotor-specific parameters) and sends commands to `rotctld`. It should be combined from three main functions. First uses AOS, LOS, TLE and returns a list of time, azimuth, and elevation tuples. Second uses this list and returns a list of time and `rotctld` arguments tuples. Last uses returned list and pass the arguments to `rotctld` in specific moments.
  - Utils. This component is intended for easy control rotor in manual receptions. For example, it may to contains a function for start tracing a satellite by the provided name. Probably, utils shouldn't be used by station code, but only by humans. Maybe it will be useful to allow call the utils using the station CLI.

