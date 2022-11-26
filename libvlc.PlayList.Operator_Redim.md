# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList).Operator_Redim

## Method signature
```realbasic
 Sub Operator_Redim(NewBounds As Integer)
```

## Remarks
Truncates the playlist to the `NewBounds`. This method cannot be used to enlarge the playlist, only to shorten it. Pass a `NewBounds` of `-1` to empty the list.