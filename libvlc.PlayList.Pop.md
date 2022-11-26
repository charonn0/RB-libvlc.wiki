# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList).Pop

## Method signature
```realbasic
 Function Pop() As libvlc.Medium
```

## Remarks
Removes the last Medium from the playlist and returns it. If the playlist is empty then an `OutOfBoundsException` will be raised.

## See also
* [PlayList.Append](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Append)