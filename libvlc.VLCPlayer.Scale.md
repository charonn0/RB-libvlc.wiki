# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer).Scale

## Property declaration
```realbasic
 Dim Scale As Single
 ```
## Remarks
Gets and sets the current scaling factor. The scaling factor is expressed as a non-zero positive multiplier of the video's unscaled dimensions (`1.0`). For example, a scale of `2.5` is 250% of unscaled and a scale of `0.5` is 50% of unscaled. `0.0` is a special value which will scale the video to fit the output window/control.

## See also
* [VLCPlayer.GetVideoDimensions](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.GetVideoDimensions)