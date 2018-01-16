# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer).Media

## Method signatures
```vbnet
 Function Media() As libvlc.Medium
 Sub Media(Assigns NewMedium As libvlc.Medium)
 ```

## Remarks
Gets and sets the current [Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium) for the player.

Because the `Medium` class can [automatically convert from a FolderItem or String](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.Operator_Convert), you may assign a FolderItem or string using this method.

## Examples
This example assigns a FolderItem object as the Media.
```vbnet
  Dim player As New VLCPlayer
  player.Media = GetFolderItem("C:\example\music.mp3")
  player.Play()
```
This example assigns a URL string as the Media.
```vbnet
  Dim player As New VLCPlayer
  player.Media = "http://www.example.com/video/test.mpg"
  player.Play()
```

## See also
* [VLC URLs](https://github.com/charonn0/RB-libvlc/wiki/VLC-URLs)