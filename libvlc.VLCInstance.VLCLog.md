# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[VLCInstance](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCInstance).VLCLog

## Event definition
```vbnet
 Event Sub VLCLog(Level As Integer, Context As Ptr, Format As String, Args As String) 
```

## Remarks
**Note**: This event is never actually raised due to a poor design choice by libvlc (specifically, use of a non-portable calling convention in the debug callback function).

This event would be raised when VLC emits a logging message.