# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).PlayerState

## Enumeration
```realbasic
 Protected Enum PlayerState
   Idle=0
   Opening=1
   Buffering=2
   Playing=3
   Paused=4
   Stopping=5
   Ended=6
   Error=7
```

## Remarks
Used by the [VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.CurrentState) class (and elsewhere) to indicate the current state of the player.