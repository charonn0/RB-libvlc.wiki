# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayLists](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists).ListPlayer

## Class Declaration
```vbnet
 Protected Class ListPlayer
 Inherits libvlc.VLCInstance
```

## Remarks
This class plays a [PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList). A `ListPlayer` can be associated with an external instance of [VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer) by setting its `TruePlayer` property, or it will construct one internally as needed.

## Event Definitions
* [VLCLog](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCInstance.VLCLog)

## Methods
* [Constructor](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.Constructor)
* [EmbedWithin](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.EmbedWithin)
* [MoveNext](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.MoveNext)
* [MovePrev](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.MovePrev)
* [Operator_Compare](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.Operator_Compare)
* [Pause](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.Pause)
* [Play](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.Play)
* [Stop](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.Stop)

## Properties
* [CanMoveNext As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.CanMoveNext)
* [CanMovePrev As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.CanMovePrev)
* [CurrentState As libvlc.PlayerState](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.CurrentState)
* [IsPlaying As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.IsPlaying)
* [LengthMS As Int64](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.LengthMS)
* [ListCount As Integer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.ListCount)
* [ListIndex As Integer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.ListIndex)
* [PlayList As libvlc.PlayLists.PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.PlayList)
* [PlayMode As libvlc.PlaybackMode](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.PlayMode)
* [TimeMS As Int64](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.TimeMS)
* [TruePlayer As VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.TruePlayer)

## See also
* [PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList)
