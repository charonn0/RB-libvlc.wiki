# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium).Operator_Convert

## Method signatures
```vbnet
 Sub Operator_Convert(FromFolderItem As FolderItem)
 Sub Operator_Convert(FromPtr As Ptr)
 Sub Operator_Convert(FromURL As String)
```

## Remarks
Constructs a Medium instance from the specified FolderItem, [URL](https://github.com/charonn0/RB-libvlc/wiki/VLC-URLs), or VLC pointer (internal use only). 

## Example
```vbnet
 Dim fromfile As libvlc.Medium = GetFolderItem("C:\foo\music.mp3")
 Dim fromurl As libvlc.Medium = "http://www.example.com/music.mp3"
```