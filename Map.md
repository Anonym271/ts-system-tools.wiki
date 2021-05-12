The map is a GUI component that is not contained in the Scenario.dat file. Its definitions are stored under `./SCREEN.pak/MapSelect/map.csv` in the following simple manner:

|Date|Hanabi Pos|Hanabi Jump|Rikka Pos|Rikka Jump|Matsuri Pos|Matsuri Jump|Izumi Pos|Izumi Jump|Nagi Pos|Nagi Jump|
|----|----------|-----------|---------|----------|-----------|------------|---------|----------|--------|---------|
|6/17|1|b02a|10|b02b|7|b02c|8|b02d|5|b02e|
|6/18|6|b03a|8|b03b|7|b03c|4|b03d|1|b03e|
|6/19|9|b04a|8|b04b|7|b04c|2|b04d|6|b04e|
|...|...|...|...|...|...|...|...|...|...|...|

* The `Date` column works as the identifier that is used in the corresponding `map` call (meaning `map   "6/16"` would use the first row in the above table).
* The `X Pos` columns specify the position of character X as a number from `1` to `11` (fix points on the map) or `-1` if the character should not be shown.
* And finally the `X Jump` columns define to which scene label the program should jump if character X was selected. Note that this won't use the @-syntax of the compiled scripts (e.g. `b02a@b02a`). Instead just one part `label` is given (`b02a`) and the program will automatically jump to `label@label`.

The csv file additionally contains a `_web`, a `_push` and a `_tech` version of each map layout. I currently have no idea what they are used for or when they get called (because the disassembled original Scenario.dat does not call any of them directly at least).