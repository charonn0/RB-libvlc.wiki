# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[ListPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer).Play

## Method signatures
```realbasic
 Sub Play()
 Sub Play(Index As Integer)
 Sub Play(Media As libvlc.Medium)
 Function Play(Index As Integer = -1, StartPaused As Boolean = False) As Boolean
```

## Remarks
Begins or resumes playback. Pass the index of a medium in the PlayList to begin playing at that index. Pass a [Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium) which is already in the PlayList to begin playing at the medium's index.

### `Function Play(Integer, Boolean) As Boolean`
If `StartPaused=True` then the current medium is loaded and then put into the "paused" state. Returns `True` if the medium was loaded/started(/paused) successfully.