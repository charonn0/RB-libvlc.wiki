# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer).AudioTrackIndex ([Deprecated](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.AudioTrackList.CurrentTrackID))

## Method signatures
```vbnet
 Function AudioTrackIndex(TrackID As Integer) As Integer
```

## Remarks
Note: This method has been deprecated in favor of `VLCPlayer.AudioTracks.CurrentTrackID`.

Returns the index of the audio track corresponding to `TrackID`.