# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayLists](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists).Create

##Method signatures
```vbnet
 Protected Function Create(MediaFiles() As FolderItem) As libvlc.PlayLists.PlayList
 Protected Function Create(Media() As libvlc.Medium) As libvlc.PlayLists.PlayList
 Protected Function Create(MediaURLs() As String) As libvlc.PlayLists.PlayList
```

##Remarks
Creates a [PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList) from the specified array of media, begins playback, and returns a reference to the list.