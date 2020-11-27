# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer).AudioTrack ([Deprecated](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.AudioTrackList.CurrentTrackID))

## Method signatures
```vbnet
 Function AudioTrack() As Integer
 Sub AudioTrack(Assigns NewTrack As Integer)
```

## Remarks
Note: This method has been deprecated in favor of `VLCPlayer.AudioTracks.CurrentTrackID`.

Gets and sets the ID (not the index) of the current audio track.