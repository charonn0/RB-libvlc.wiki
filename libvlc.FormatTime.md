# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).FormatTime

##Method signature
```vbnet
 Protected Function FormatTime(Milliseconds As Int64) As String
```

##Remarks
Formats the period of time denoted by `Milliseconds` as `HH:MM:SS`. For example:
* `FormatTime(6000000)="1:40:00"`
* `FormatTime(60000)="1:00"`
* `FormatTime(123456789)="34:17:36"`

##See also
* [VLCPlayer.LengthMS](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.LengthMS)
* [VLCPlayer.TimeMS](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.TimeMS)
* [Medium.DurationMS](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.DurationMS)