# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[VLCMediaPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer).IsPlaying

##Property declaration
```vbnet
 Dim IsPlaying As Boolean
 ```
##Remarks
Returns `True` if the player is currently playing. NOTE: Use [VLCPlayer.CurrentState](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.CurrentState) for more detailed information about the current state of the player. In particular, `IsPlaying` will return `False` while the medium is being loaded after calling `VLCPlayer.Play`.