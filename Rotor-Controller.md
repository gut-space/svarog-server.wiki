[This page](https://github.com/gut-space/svarog/wiki/spx-02-rotor) discusses how to control the SPX-02 rotor. Now we need software that will take advantage of this. It's possible to do it with gpredict, but it's graphical and requires heavy dependencies (GTK).

Here's a proposed design for the OrbTracker

## Requirements

* The tool must be command-line.
* The tool must take minimal parameters: AOS, LOS, sat-name. Remaining parameters (IP address, port of the rotcltd, rotor limits, in the future also rotor conflicts) should be stored in a config file that's shared between all executions.
* The tool will send commands to `rotctld`, which will perform the actual rotation operations.

## Design

If started before AOS, the tool will sleep till shortly before AOS, so there is time to move antenna to the direction expected at AOS.

After AOS, it will be doing the following things in loop until exit conditions are met:
  - move rotor to the position in the middle of interval
  - read rotor position
  - wait for interval

Exit criteria are (whichever comes first):
  - LOS time reached
  - altitude below min_elevation
  - the next rotor movement would move it into conflict area
  - the next rotor movement would move it past the limits

During the operation, 3 sets of positions are written to a CSV file:
  - calculated sat position
  - rotor position after each command
  - actual rotor position read from the rotor

After the exit criteria are met, the software waits till LOS, moves antenna to parking position and quits. The reason for this wait is that we want to keep the antenna roughly pointed in the right direction, even if we can't track the sat anymore.

The predictions will use code similar to what is done in `_calculate_series` in [tle_diagrams.py](https://github.com/gut-space/svarog/blob/master/server/app/tle_diagrams.py).

## Open questions

**Q1**: should this be part of Svarog repo or separate? (Tomek: I'm slightly leaning towards separate, but I'm also ok with using svarog repo).

**Q2**: How should the TLE data be handled?

OPTION 1:
* TLE parameters are specified from the command line. Pro: no initial setup required. Con: more complicated usage.

OPTION 2:
* sat name is specified from the command line, the TLE parameters are stored in a catalog file that has many TLE data. This approach is slightly more complex in the sense that is requires some prior setup, but is much easier to used after the initial setup is done. Also, we can use [existing mechanism](https://github.com/gut-space/svarog/blob/master/station/orbitdb.py) for updating the catalog.

