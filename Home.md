Welcome to the raspi-iot wiki!

This is just noteworthy for now:

## Concept
The daemon manages multiple devices.
Tasks define units of work that can be run against specific devices.
Units of work are run on a timeshare basis. Each unit is allocated a set time (configured) and it must complete its work by this time.
