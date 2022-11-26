# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList).TimeMS

## Property declaration
```realbasic
 Dim TimeMS As Int64
```

## Remarks
Gets the overall position within the playlist, in milliseconds. The return value is the time up until the beginning of the currently playing item; add the [TimeMS property of the VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.TimeMS) that's playing the list to determine the exact `TimeMS` of the list.

## See also
* [PlayList.LengthMS](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.LengthMS)