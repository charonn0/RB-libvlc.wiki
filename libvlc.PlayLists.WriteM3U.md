# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayLists](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists).WriteM3U

## Method signatures
```vbnet
 Protected Sub WriteM3U(Media() As libvlc.Medium, WriteTo As FolderItem, ListName As String = "", Overwrite As Boolean = False)
 Protected Sub WriteM3U(Media() As libvlc.Medium, WriteTo As Writeable, ListName As String = "")
```

## Remarks
Writes an M3U playlist from an array of `Medium` objects.

## See also
* [PlayList.Save](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Save)
* [ReadM3U](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ReadM3U)