# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer).VLCLog

## Event signature
```realbasic
 Event Sub VLCLog(Level As Integer, Context As Ptr, Format As String, Args As String)
```

## Remarks
Raised when libvlc emits a logging message.