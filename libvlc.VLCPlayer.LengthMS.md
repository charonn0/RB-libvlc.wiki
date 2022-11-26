# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer).LengthMS

## Property declaration
```realbasic
 Dim LengthMS As Int64
 ```
## Remarks
Returns the total length of the [currently playing medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.Media), in milliseconds. If the player is not currently playing then this value will be `-1`. Use [Medium.DurationMS](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.DurationMS) to query the duration of a non-playing medium.

## See also
* [libvlc.FormatTime](https://github.com/charonn0/RB-libvlc/wiki/libvlc.FormatTime)
* [VLCPlayer.TimeMS](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.TimeMS)