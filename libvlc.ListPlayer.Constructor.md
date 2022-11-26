# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[ListPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer).Constructor

## Method signatures
```realbasic
 Sub Constructor()
 Sub Constructor(UsePlayer As libvlc.VLCPlayer)
 Protected Sub Constructor(FromPtr As Ptr, AddRef As Boolean)
```

## Remarks
Creates a new ListPlayer instance. If `UsePlayer` is specified then it is assigned to `ListPlayer.TruePlayer`.