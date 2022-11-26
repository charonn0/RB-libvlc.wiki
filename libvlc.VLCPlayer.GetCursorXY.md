# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer).GetCursorXY

## Method signatures
```realbasic
 Function GetCursorXY(Optional VideoIndex As Integer) As REALbasic.Point
```

## Remarks
Returns the mouse position relative to the video's unscaled size (i.e. not in screen pixels.) VLC supports multiple video streams. If you want a stream other than the first/only one, pass the index.