# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[ListPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer).Load

## Method signatures
```realbasic
 Sub Load(Added() As FolderItem)
 Sub Load(Added() As libvlc.Medium)
```

## Remarks
Appends media to the playlist from the specified array of [Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium) or `FolderItem` objects. This is more efficient than appending them individually.

## See also
* [PlayList.Load](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Load)
* [ListPlayer.LoadM3U](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer.LoadM3U)