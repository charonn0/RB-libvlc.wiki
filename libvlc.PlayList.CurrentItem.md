# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList).CurrentItem

## Property declaration
```realbasic
 Dim CurrentItem As libvlc.Medium
```

## Remarks
Gets and sets the current [Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium) in the PlayList. 

You may only set a `Medium` that is already in the list; if the specified `Medium` can't be found then an exception will be raised. To add a new `Medium` use the [Append](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Append) or [Insert](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Insert) methods.