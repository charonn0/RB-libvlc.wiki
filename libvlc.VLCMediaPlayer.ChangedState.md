# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[VLCMediaPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer).ChangedState

## Event signature
```realbasic
 Event Sub ChangedState()
```

## Remarks
Raised when the player has changed state. Playback occurs asynchronously on a separate (OS-level) thread. As such, the player might transition through several states before this event is raised; this event won't be raised if the player transitions back to its previous state quickly (e.g. `ERROR`->`OPENING`->`ERROR`). 

## See also
* [VLCMediaPlayer.CurrentState](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.CurrentState)