# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[Meta](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta).TrackList

## Class Declaration
```realbasic
 Protected Class TrackList
 Inherits libvlc.Meta.LinkedList
```

## Remarks
This class is a linked list of [libvlc_track_description_t](https://www.videolan.org/developers/vlc/doc/doxygen/html/structlibvlc__track__description__t.html) data structures. Pass a `Ptr` to the first element of the list to the Constructor, then use the `Item` method to access the members of the list.

## Methods
* [Constructor](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.TrackList.Constructor)
* [Count](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.LinkedList.Count)
* [ID](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.TrackList.ID)
* [IndexOf](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.TrackList.IndexOf)
* [Item](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.LinkedList.Item)
* [Name](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.TrackList.Name)

## See also
* [LinkedList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.LinkedList)