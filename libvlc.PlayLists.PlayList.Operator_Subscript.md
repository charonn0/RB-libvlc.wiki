# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayLists](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists).[PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList).Operator_Subscript

## Method signatures
```vbnet
 Function Operator_Subscript(Index As Integer) As libvlc.Medium
 Sub Operator_Subscript(Index As Integer, Assigns NewMedia As libvlc.Medium)
```

## Remarks
Gets and sets the [Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium) at `index` in the PlayList. If there is not item at `index` then an OutOfBoundsException will be raised.

`Operator_Subscript` is invoked when you use array-access syntax on an instance of a class. For example, in the expression `SomeObject(1)`, the subscript is `(1)`. 

## Syntax example
This example adds two media streams to the playlist and then swaps their order in the list:

```vbnet
  Dim lst As New libvlc.PlayLists.PlayList
  lst.Append("http://www.example.com/movie1.mp4")
  lst.Append(GetFolderItem("C:\example\movie2.avi"))
  
  ' swap playlist items using array syntax
  Dim item As libvlc.Medium = lst(1)
  lst(1) = lst(0)
  lst(0) = item
```
