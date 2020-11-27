# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayLists](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists).ReadM3U

## Method signatures
```vbnet
 Protected Function ReadM3U(ReadFrom As FolderItem) As libvlc.Medium()
 Protected Function ReadM3U(ReadFrom As Readable) As libvlc.Medium()
```

## Remarks
Reads an M3U playlist and returns the resulting array of `Medium` objects.

## See also
* [PlayList.Load](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Load)
* [WriteM3U](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.WriteM3U)