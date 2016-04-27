# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[Meta](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta).ModuleList

##Class Declaration
```vbnet
 Public Class ModuleList
 Inherits libvlc.Meta.LinkedList
```

##Remarks
This class is a linked list of [libvlc_module_description_t](https://www.videolan.org/developers/vlc/doc/doxygen/html/structlibvlc__module__description__t.html) data structures. Pass a `Ptr` to the first element of the list to the Constructor, then use the `Item` method to access the members of the list.

##Methods
* [Constructor](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.ModuleList.Constructor)
* [Count](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.LinkedList.Count)
* [Item](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.LinkedList.Item)

##See also
* [LinkedList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.LinkedList)