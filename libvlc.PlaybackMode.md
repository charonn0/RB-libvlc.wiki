# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).PlaybackMode

## Enumeration
```vbnet
 Protected Enum PlaybackMode
   Default
   Looping
   Repeat
```

## Remarks
Used to set the looping mode for a [ListPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.PlayMode).

* Default: The player plays each track in order and stops when it reaches the end of the list.
* Looping: The player plays each track in order and starts over from the beginning when it reaches the end of the list.
* Repeat: The player repeats the current track until the mode is changed again.

