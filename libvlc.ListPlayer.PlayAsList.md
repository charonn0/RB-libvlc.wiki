# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[ListPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer).Play

## Method signatures
```vbnet
 Protected Function Play(MediaFiles() As FolderItem) As libvlc.ListPlayer
 Protected Function Play(Media() As libvlc.Medium) As libvlc.ListPlayer
 Protected Function Play(MediaURLs() As String) As libvlc.ListPlayer
```

## Remarks
Creates a [ListPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer) from the specified array of media and returns a reference to the player.