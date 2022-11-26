# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList).Create

## Method signatures
```realbasic
 Shared Function Create(MediaFiles() As FolderItem) As libvlc.PlayList
 Shared Function Create(Media() As libvlc.Medium) As libvlc.PlayList
 Shared Function Create(MediaURLs() As String) As libvlc.PlayList
```

## Remarks
Creates a [PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList) from the specified array of media and returns a reference to the list.