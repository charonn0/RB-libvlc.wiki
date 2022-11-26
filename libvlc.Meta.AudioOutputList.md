# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[Meta](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta).AudioOutputList

## Class Declaration
```realbasic
 Protected Class AudioOutputList
 Inherits libvlc.Meta.LinkedList
```

## Remarks
This class is a linked list of [libvlc_audio_output_t](https://www.videolan.org/developers/vlc/doc/doxygen/html/structlibvlc__audio__output__t.html) data structures. Pass a `Ptr` to the first element of the list to the Constructor, then use the `Item` method to access the members of the list.

## Methods
* [Constructor](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.AudioOutputList.Constructor)
* [Count](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.LinkedList.Count)
* [Description](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.AudioOutputList.Description)
* [Item](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.LinkedList.Item)
* [Name](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.AudioOutputList.Name)

## See also
* [LinkedList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.LinkedList)