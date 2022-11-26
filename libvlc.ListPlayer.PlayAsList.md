# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[ListPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer).PlayAsList

## Method signatures
```realbasic
 Shared Function PlayAsList(MediaFiles() As FolderItem, Optional TruePlayer As libvlc.VLCPlayer) As libvlc.ListPlayer
 Shared Function PlayAsList(Media() As libvlc.Medium, Optional TruePlayer As libvlc.VLCPlayer) As libvlc.ListPlayer
 Shared Function PlayAsList(MediaURLs() As String, Optional TruePlayer As libvlc.VLCPlayer) As libvlc.ListPlayer
```

## Remarks
Creates a [ListPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer) from the specified array of media and returns a reference to the player. If `TruePlayer` is specified then the `ListPlayer` will use it, otherwise it will create an internal player.