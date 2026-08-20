# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer).EmbedWithin

## Method signatures
```realbasic
 Sub EmbedWithin(Parent As RectControl)
 Sub EmbedWithin(Parent As Window)
 Sub EmbedWithin(Parent As Integer)
```

## Remarks
Embeds the player's video output in the specified RectControl, Window, or window handle. The video output (if any) superimposes upon and obscures the Parent, and will move and resize automatically as the Parent does.

Set this to `0` or another Parent to dissociate video output from a previously set Parent.

## See also
* [VLCPlayer.EmbeddedWithin](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.EmbeddedWithin)
* [VLCMediaPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer), a standard Xojo rect control for placing video output in the IDE