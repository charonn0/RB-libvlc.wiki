# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer).Media

## Property declaration
```realbasic
 Dim Media As libvlc.Medium
 ```

## Remarks
Gets and sets the current [Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium) for the player.

Because the `Medium` class can [automatically convert from a FolderItem or String](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.Operator_Convert), you may assign a FolderItem or string to this property directly.

## Examples
This example assigns a FolderItem object as the Media.
```realbasic
  Dim player As New VLCPlayer
  player.Media = GetFolderItem("C:\example\music.mp3")
  player.Play()
```
This example assigns a URL string as the Media.
```realbasic
  Dim player As New VLCPlayer
  player.Media = "http://www.example.com/video.mpg"
  player.Play()
```

## See also
* [VLC URLs](https://github.com/charonn0/RB-libvlc/wiki/VLC-URLs)