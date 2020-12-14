# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium).SubItems

## Property declaration
```vbnet
Dim SubItems As libvlc.PlayLists.PlayList
```

## Remarks
Returns a [PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList), representing the sub-items of the `Medium`. Subitems are `Medium` objects representing things like audio CD tracks, playlist file entries, etc. If there are no subitems then the `PlayList` will be empty (but not `Nil`).