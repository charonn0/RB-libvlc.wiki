# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).Medium

## Class Declaration
```realbasic
 Protected Class Medium
 Inherits libvlc.VLCInstance
```

## Remarks
This class represents a single [media resource](https://github.com/charonn0/RB-libvlc/wiki/VLC-URLs). Media resources can be a local file, a network resource such as an HTTP(S) download or real-time stream, a device such as the user's camera, and other types of media. 

You will primarily use the `Operator_Convert(FolderItem)` and `Operator_Convert(String)` methods to create instances of this class. Calling the `Constructor()` with the `New` keyword is for duplicating another instance or other advanced features.

## Example
```realbasic
 Dim m As libvlc.Medium = "http://media.example.com/foo.mp3" ' Operator_Convert(String)
 Dim p As New VLCPlayer
 p.Media = m
 If Not p.Play() Then MsgBox("Unable to play media!")
```

## Methods
* [AddOption](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.AddOption)
* [Constructor](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.Constructor)
* [Operator_Compare](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.Operator_Compare)
* [Operator_Convert](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.Operator_Convert)
* [Parse](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.Parse)
* [SaveMetaData](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.SaveMetaData)

## Properties
The following properties correspond to metadata about the medium and are not individually documented:
* Actors As String
* Album As String
* AlbumArtist As String
* Artist As String
* Artwork As Picture
* ArtworkURL As String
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
* URL As String (not to be confused with the `MediaURL` property below.)

### Other properties
* [AllowFetchArtwork As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.AllowFetchArtwork)
* [CurrentState As libvlc.PlayerState](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.CurrentState)
* [DurationMS As Int64](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.DurationMS)
* [Handle As Ptr](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.Handle)
* [IsParsed As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.IsParsed)
* [MediaFile As FolderItem](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.MediaFile)
* [MediaURL As String](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.MediaURL)
* [SubItems As PlayList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.SubItems)
* [TrackList As MediaTrackList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.TrackList)
* [Type As MediaType](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.Type)