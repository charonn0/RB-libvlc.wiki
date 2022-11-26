# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).VLCTimeUntil

## Method signature
```realbasic
 Protected Function VLCTimeUntil(PointInTime As Int64) As Int64
```
## Remarks
Returns the number of Microseconds until (or since) the VLCTimeNow matches the specified PointInTime. Points in the past will be negative.