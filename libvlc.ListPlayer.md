# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).ListPlayer

## Class Declaration
```realbasic
 Protected Class ListPlayer
 Inherits libvlc.VLCInstance
```

## Remarks
This class plays a [PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList). A `ListPlayer` can be associated with an external instance of [VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer) by setting its `TruePlayer` property, or it will construct one internally as needed.

## Methods
* [Append](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.Append)
* [Constructor](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.Constructor)
* [EmbedWithin](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.EmbedWithin)
* [Insert](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.Insert)
* [Item](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.Item)
* [Load](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.Load)
* [LoadM3U](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.LoadM3U)
* [MoveNext](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.MoveNext)
* [MovePrev](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.MovePrev)
* [Operator_Compare](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.Operator_Compare)
* [Pause](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.Pause)
* [Play](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.Play)
* [Remove](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.Remove)
* [Stop](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.Stop)

## Properties
* [CanMoveNext As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.CanMoveNext)
* [CanMovePrev As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.CanMovePrev)
* [CurrentState As libvlc.PlayerState](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.CurrentState)
* [IsPlaying As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.IsPlaying)
* [LengthMS As Int64](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.LengthMS)
* [ListCount As Integer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.ListCount)
* [ListIndex As Integer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.ListIndex)
* [PlayList As libvlc.PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.PlayList)
* [PlayMode As libvlc.PlaybackMode](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.PlayMode)
* [TimeMS As Int64](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.TimeMS)
* [TruePlayer As VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.TruePlayer)

## Shared methods
* [PlayAsList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.PlayAsList)

## See also
* [PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList)
