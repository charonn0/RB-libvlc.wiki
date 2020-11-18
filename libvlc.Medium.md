# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).Medium

## Class Declaration
```vbnet
 Protected Class Medium
 Inherits libvlc.VLCInstance
```

## Remarks
This class represents a single [media resource](https://github.com/charonn0/RB-libvlc/wiki/VLC-URLs). Media resources can be a local file, a network resource such as an HTTP(S) download or real-time stream, a device such as the user's screen, and other types of media. In libvlc 3.0 and newer you can also create a `Medium` from a `MemoryBlock` or `Readable` object.

You will primarily use the `Operator_Convert(FolderItem)` and `Operator_Convert(String)` methods to create instances of this class. Calling the `Constructor()` with the `New` keyword is for duplicating another instance or other advanced features.

## Example
```vbnet
 Dim m As libvlc.Medium = "http://media.example.com/foo.mp3" ' Operator_Convert(String)
 Dim p As New VLCPlayer
 p.Media = m
 If Not p.Play() Then MsgBox("Unable to play media!")
```

## Event Definitions
* [VLCLog](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCInstance.VLCLog)

## Methods
* [AddOption](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.AddOption)
* [Constructor](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.Constructor)
* [DurationMS](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.DurationMS)
* [GetStats](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.GetStats)
* [IsParsed](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.IsParsed)
* [MediaFile](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.MediaFile)
* [MediaURL](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.MediaURL)
* [Operator_Compare](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.Operator_Compare)
* [Operator_Convert](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.Operator_Convert)
* [Parse](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.Parse)
* [TrackList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.TrackList)
* [Type](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.Type)

## Properties
The following properties correspond to metadata about the medium and are not individually documented:
* Actors As String
* Album As String
* AlbumArtist As String
* Artist As String
* Artwork As Picture
* Copyright As String
* Date As String
* Description As String
* Director As String
* DiscNumber As String
* DiscTotal As String
* EncodedBy As String
* Episode As String
* Genre As String
* Language As String
* Publisher As String
* Rating As String
* Season As String
* Setting As String
* ShowName As String
* Title As String
* TrackID As String
* TrackNumber As String
* TrackTotal As String
* URL As String (not to be confused with the [MediaURL](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.MediaURL) method.)

### Other properties
* [CurrentState As libvlc.PlayerState](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.CurrentState)
* [Handle As Ptr](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.Handle)