# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayLists](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists).Play

##Method signatures
```vbnet
 Protected Function Play(MediaFiles() As FolderItem) As libvlc.PlayLists.ListPlayer
 Protected Function Play(Media() As libvlc.Medium) As libvlc.PlayLists.ListPlayer
 Protected Function Play(MediaURLs() As String) As libvlc.PlayLists.ListPlayer
```

##Remarks
Creates a [PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList) from the specified array of media, begins playback, and returns a reference to the caller.