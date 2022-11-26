# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer).Constructor

## Method signatures
```realbasic
 Sub Constructor()
 Sub Constructor(Medium As libvlc.Medium)
 Protected Sub Constructor(FromPtr As Ptr, AddRef As Boolean)
```

## Remarks
Creates a new VLCPlayer instance. You may optionally pass an initial medium to play, or a raw VLC player ptr.