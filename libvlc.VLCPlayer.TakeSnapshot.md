# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer).TakeSnapshot

## Method signature
```realbasic
 Function TakeSnapshot(Optional VideoIndex As Integer) As Picture
 ```
## Remarks
Captures a frame from the video stream. VLC supports multiple video streams. If you want a stream other than the first/only one, pass the index.