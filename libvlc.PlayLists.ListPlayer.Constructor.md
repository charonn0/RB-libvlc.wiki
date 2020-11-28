# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayLists](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists).[ListPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer).Constructor

## Method signatures
```vbnet
 Sub Constructor()
 Sub Constructor(UsePlayer As libvlc.VLCPlayer)
 Protected Sub Constructor(FromPtr As Ptr, AddRef As Boolean)
```

## Remarks
Creates a new ListPlayer instance. If `UsePlayer` is specified then it is assigned to `ListPlayer.TruePlayer`.