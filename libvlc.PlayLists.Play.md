# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayLists](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists).Play

## Method signatures
```vbnet
 Protected Function Play(MediaFiles() As FolderItem) As libvlc.PlayLists.ListPlayer
 Protected Function Play(Media() As libvlc.Medium) As libvlc.PlayLists.ListPlayer
 Protected Function Play(MediaURLs() As String) As libvlc.PlayLists.ListPlayer
```

## Remarks
Creates a [ListPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer) from the specified array of media and returns a reference to the player.