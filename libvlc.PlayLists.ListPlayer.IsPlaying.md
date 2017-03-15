# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayLists](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists).[ListPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer).IsPlaying

## Property declaration
```vbnet
 Dim IsPlaying As Boolean
 ```
## Remarks
Returns `True` if the player is currently playing. NOTE: Use [ListPlayer.CurrentState](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.CurrentState) for more detailed information about the current state of the player. In particular, `IsPlaying` will return `False` for an indeterminate period of time after calling the `ListPlayer.Play` while the medium is being loaded.