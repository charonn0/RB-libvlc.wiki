# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[VLCInstance](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCInstance).VLCLog

## Event definition
```vbnet
 Event Sub VLCLog(Level As Integer, Context As Ptr, Format As String, Args As String) 
```

## Remarks
This event is raised when VLC emits a logging message.