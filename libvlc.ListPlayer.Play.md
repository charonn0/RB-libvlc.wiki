# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[ListPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer).Play

## Method signatures
```vbnet
 Sub Play()
 Sub Play(Index As Integer)
 Sub Play(Media As libvlc.Medium)
```

## Remarks
Begins or resumes playback. Pass the index of a medium in the PlayList to begin playing at that index. Pass a [Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium) which is already in the PlayList to begin playing at the medium's index.