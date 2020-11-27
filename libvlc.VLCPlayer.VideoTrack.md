# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer).VideoTrack ([Deprecated](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.VideoTrackList.CurrentTrackID))

## Method signatures
```vbnet
 Function VideoTrack() As Integer
 Sub VideoTrack(Assigns NewTrack As Integer)
```

## Remarks
Note: This method has been deprecated in favor of `VLCPlayer.VideoTracks.CurrentTrackID`.

Gets and sets the ID (not the index) of the current video track.