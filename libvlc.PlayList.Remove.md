# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList).Remove

## Method signature
```realbasic
 Sub Remove(Index As Integer)
```

## Remarks
Removes the [Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium) at `index` from the PlayList. If there is not item at `index` then an OutOfBoundsException will be raised.