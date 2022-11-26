# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer).GetVideoDimensions

## Method signatures
```realbasic
 Function GetVideoDimensions(Optional VideoIndex As Integer) As REALbasic.Rect
```

## Remarks
Returns the video's unscaled dimensions. VLC supports multiple video streams. If you want a stream other than the first/only one, pass the index.