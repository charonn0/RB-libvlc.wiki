# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayLists](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists).[PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList).Load

## Method signatures
```vbnet
 Function Load(M3U As FolderItem) As Integer
 Sub Load(Added() As libvlc.Medium)
 Function Load(M3U As Readable) As Integer
```

## Remarks
Appends media to the playlist, either from the specified array of Medium objects or from the specified M3U playlist. When reading a M3U file the number of tracks is returned.

## See also
* [PlayList.Save](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Save)
* [libvlc.PlayLists.ReadM3U](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ReadM3U)