# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer).SubtitleIndex ([Deprecated](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.SubtitlesTrackList.CurrentIndex))

## Method signatures
```vbnet
 Function SubtitleIndex() As Integer
 Sub SubtitleIndex(Assigns NewIndex As Integer)
 ```

## Remarks
Note: This method has been deprecated in favor of `VLCPlayer.SubtitlesTracks.CurrentIndex`.

Gets and sets the index of the current subtitle track.