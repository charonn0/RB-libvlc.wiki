# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[PlayLists](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists).PlayList

## Class Declaration
```vbnet
 Protected Class PlayList
 Inherits libvlc.VLCInstance
```

## Remarks
This class represents an ordered array of [Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium) objects. It overloads the array-access operators allowing you to treat it as if it were an actual array type:

```xojo
  Dim list As New libvlc.PlayList
  ' build the list
  list.Append("https://example.com/music.mp3")
  list.Append(GetFolderItem("C:\example\video.mp4"))
  list.Append("dvd:///Z:/")
  
  ' swap the first and last items
  Dim tmp As libvlc.Medium = list(0)
  list(0) = list(list.Count - 1)
  list(list.Count - 1) = tmp
  
  ' remove the second item in the list
  list.Remove(1)
  
  ' insert an item at a specific index, shifting the rest of the list down by 1
  list.Insert(0, "mms://192.168.1.1:1234/foo/stream")
  
  ' sort the array by Title
  list.Sort()
  
  ' sort the array by some other metadata type
  list.Sort(libvlc.MetaDataType.Rating)
  
  ' randomize the list
  list.Shuffle()
  
  ' empty the list
  ReDim list(-1)
```


## Methods
* [Append](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Append)
* [Constructor](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Constructor)
* [IndexOf](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.IndexOf)
* [Insert](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Insert)
* [~~Item~~](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Item)
* [Load](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Load)
* [Operator_Compare](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Operator_Compare)
* [Operator_Convert](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Operator_Convert)
* [Operator_Redim](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Operator_Redim)
* [Operator_Subscript](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Operator_Subscript)
* [Remove](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Remove)
* [Save](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Save)
* [Shuffle](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Shuffle)
* [Sort](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Sort)
* [SortWith](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.SortWith)

## Properties
* [Count As Integer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Count)
* [CurrentIndex As Integer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.CurrentIndex)
* [CurrentItem As Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.CurrentItem)
* [Handle As Ptr](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.Handle)
* [LengthMS As Int64](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.LengthMS)
* [ReadOnly As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.ReadOnly)
* [TimeMS As Int64](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.PlayList.TimeMS)

## See also
* [ListPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer)
* [Medium.SubItems](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.SubItems)