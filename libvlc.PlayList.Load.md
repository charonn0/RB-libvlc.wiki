# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList).Load

## Method signatures
```vbnet
 Sub Load(Added() As FolderItem)
 Sub Load(Added() As libvlc.Medium)
```

## Remarks
Appends media to the playlist, either from the specified array of Medium objects or from the specified M3U playlist. When reading a M3U file the number of tracks is returned.
