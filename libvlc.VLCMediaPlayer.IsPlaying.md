# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[VLCMediaPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer).IsPlaying

## Property declaration
```realbasic
 Dim IsPlaying As Boolean
 ```
## Remarks
Returns `True` if the player is currently playing. The player transitions through several non-"playing" states while the medium is being loaded. As such, `IsPlaying` will return `False` for an indeterminate period of time after calling `VLCMediaPlayer.Play`

Use [VLCMediaPlayer.CurrentState](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.CurrentState) for more detailed information about the current state of the player. 