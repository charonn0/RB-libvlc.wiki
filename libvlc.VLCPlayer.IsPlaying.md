# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer).IsPlaying

## Property declaration
```realbasic
 Dim IsPlaying As Boolean
 ```
## Remarks
Returns `True` if the player is currently playing. The player transitions through several non-"playing" states while the medium is being loaded. As such, `IsPlaying` will return `False` for an indeterminate period of time after calling `VLCMediaPlayer.Play`

Use [VLCPlayer.CurrentState](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.CurrentState) for more detailed information about the current state of the player. 