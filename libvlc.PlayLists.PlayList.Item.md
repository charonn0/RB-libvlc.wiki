# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayLists](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists).[PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList).Item

## Method signature
```vbnet
 Function Item(Index As Integer) As libvlc.Medium
```

## Remarks
Returns the [Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium) at `index` in the PlayList. If there is not item at `index` then an OutOfBoundsException will be raised.