# Ensoniq ESQ-1 Adaptation

## Contributors
[Mark Peters](https://github.com/Mostelin)

## Notes

This adaptation should also work with the Ensoniq ESQ-M and Ensoniq SQ-80, which share sysex codes and program and bank structure with the ESQ-1.

Work started on 24 November 2021.

## Status

* Reads/writes programs from/to ESQ-1
* Reads bank from ESQ-1
* Imports from computer
* Displays names extracted from programs
* Adopts new name if a duplicate program is loaded 

## Not implemented

* Saving edited names to the ESQ-1

## Issues

1. Cannot slow down auto-detect. Synth responds in ~56 milliseconds, but by then the software has already reported no synth found.
1. Only works on channel 1.
1. Program import often just does nothing. If this is due to duplication a log message would help and explain.

## Limitations

* ESQ-1: writing to a specific memory location is not permitted.
* ESQ-1: writing to or reading from cartridge banks is not permitted.

## References

[ESQ-1 Musician's Manual](http://www.buchty.net/ensoniq/files/manuals/ESQ1-MANUAL_TOTAL.pdf)

[ESQ-1 Software Version 3 Update](http://www.buchty.net/ensoniq/files/manuals/os3u.pdf)

[ESQ-M Musician's Manual](http://www.buchty.net/ensoniq/files/manuals/ESQm.pdf)

[SQ-80 Musician's Manual](http://www.buchty.net/ensoniq/files/manuals/ESQm.pdf)