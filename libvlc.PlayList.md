# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).PlayList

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
* [Append](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Append)
* [Constructor](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Constructor)
* [IndexOf](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.IndexOf)
* [Insert](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Insert)
* [~~Item~~](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Item)
* [Load](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Load)
* [LoadM3U](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.LoadM3U)
* [Operator_Compare](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Operator_Compare)
* [Operator_Convert](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Operator_Convert)
* [Operator_Redim](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Operator_Redim)
* [Operator_Subscript](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Operator_Subscript)
* [Pop](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Pop)
* [Remove](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Remove)
* [Save](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Save)
* [Shuffle](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Shuffle)
* [Sort](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Sort)
* [SortWith](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.SortWith)

## Properties
* [Count As Integer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Count)
* [CurrentIndex As Integer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.CurrentIndex)
* [CurrentItem As Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.CurrentItem)
* [Handle As Ptr](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Handle)
* [LengthMS As Int64](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.LengthMS)
* [ReadOnly As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.ReadOnly)
* [TimeMS As Int64](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.TimeMS)

## Shared methods
* [Create](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayList.Create)

## See also
* [ListPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.ListPlayer)
* [Medium.SubItems](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.SubItems)