# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayLists](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists).[PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList).Item ([Deprecated](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Operator_Subscript))

## Method signature
```vbnet
 Function Item(Index As Integer) As libvlc.Medium
```

## Remarks
Note: This method has been deprecated in favor of [PlayList.Operator_Subscript](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Operator_Subscript).

Returns the [Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium) at `index` in the PlayList. If there is not item at `index` then an OutOfBoundsException will be raised.