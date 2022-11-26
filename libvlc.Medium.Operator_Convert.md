# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium).Operator_Convert

## Method signatures
```realbasic
 Sub Operator_Convert(FromFolderItem As FolderItem)
 Sub Operator_Convert(FromURL As String)
```

## Remarks
Constructs a Medium instance from the specified FolderItem or [URL](https://github.com/charonn0/RB-libvlc/wiki/VLC-URLs). 

## Example
```realbasic
 Dim fromfile As libvlc.Medium = GetFolderItem("C:\foo\music.mp3")
 Dim fromurl As libvlc.Medium = "http://www.example.com/music.mp3"
```