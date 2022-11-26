# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList).Save

## Method signatures
```realbasic
 Sub Save(WriteTo As FolderItem, ListName As String = "")
 Sub Save(WriteTo As Writeable, ListName As String = "")
```

## Remarks
Saves the current playlist as an M3U playlist. `ListName` is an optional name for the list to be included in the M3U output.

## See also
* [PlayList.Load](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Load)
* [libvlc.WriteM3U](https://github.com/charonn0/RB-libvlc/wiki/libvlc.WriteM3U)