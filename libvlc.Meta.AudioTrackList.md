# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[Meta](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta).AudioTrackList

## Class Declaration
```realbasic
 Protected Class AudioTrackList
 Inherits libvlc.Meta.TrackList
```

## Remarks
This class is a linked list of [libvlc_track_description_t](https://www.videolan.org/developers/vlc/doc/doxygen/html/structlibvlc__track__description__t.html) data structures which describe the available audio tracks for a given medium. 

Acquire an instance of this class by reading the [VLCPlayer.AudioTracks](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.AudioTracks) property, then use the `Item`, `Count`, etc. methods to access the members of the list.

## Methods
* [Constructor](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.TrackList.Constructor)
* [Count](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.LinkedList.Count)
* [ID](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.TrackList.ID)
* [IndexOf](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.TrackList.IndexOf)
* [Item](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.LinkedList.Item)
* [Name](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.TrackList.Name)

## Properties
* [CurrentTrackID As Integer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.AudioTrackList.CurrentTrackID)
* [Owner As VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.AudioTrackList.Owner)

## See also
* [LinkedList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.LinkedList)
* [TrackList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.TrackList)