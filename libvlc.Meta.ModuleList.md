# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[Meta](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta).ModuleList

## Class Declaration
```realbasic
 Protected Class ModuleList
 Inherits libvlc.Meta.LinkedList
```

## Remarks
This class is a linked list of [libvlc_module_description_t](https://www.videolan.org/developers/vlc/doc/doxygen/html/structlibvlc__module__description__t.html) data structures. Pass a `Ptr` to the first element of the list to the Constructor, then use the `Item` method to access the members of the list.

## Methods
* [Constructor](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.ModuleList.Constructor)
* [Count](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.LinkedList.Count)
* [Help](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.ModuleList.Help)
* [Item](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.LinkedList.Item)
* [LongName](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.ModuleList.LongName)
* [Name](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.ModuleList.Name)
* [ShortName](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.ModuleList.ShortName)


## See also
* [LinkedList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.LinkedList)
* [VLCInstance.AudioFilters](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCInstance.AudioFilters)
* [VLCInstance.VideoFilters](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCInstance.VideoFilters)
