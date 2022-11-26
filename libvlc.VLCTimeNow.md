# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).VLCTimeNow

## Method signature
```realbasic
 Protected Function VLCTimeNow() As Int64
```
## Remarks
Returns the current time as defined by LibVLC. The unit is the microsecond. Time increases monotonically (regardless of time zone changes and RTC adjustements). The origin is arbitrary but consistent across the whole system (e.g. the system uptime).