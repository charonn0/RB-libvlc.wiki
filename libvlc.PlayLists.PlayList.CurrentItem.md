# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayLists](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists).[PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList).CurrentItem

## Method signatures
```vbnet
 Function CurrentItem() As libvlc.Medium
 Sub CurrentItem(Assigns NewMedium As libvlc.Medium)
```

## Remarks
Gets and sets the current [Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium) in the PlayList. 

You may only set a `Medium` that is already in the list; if `NewMedium` can't be found then an exception will be raised. To add a new `Medium` use the [Append](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Append) or [Insert](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Insert) methods.