This page will describe the messages sent and received by the arduino module.

All message ends with a `\n` (new line).

## Command home

This indicate the arduino that it has to do the homing procedure. After that the position of the carier should be 0mm.

`h`

## Command tare

This command is used by the backend to tare the scale. After a tare, the weight status should be 0 grame.

`t`

## Command move

This command set the position of the carier relative to the home position

`m:{distanceInMm}`

Example

`m:0` carrier goes back home

`m:100` carrier goes to 100mm from home

## Status

TODO
