# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).VLCMediaPlayer

## Class Declaration
```realbasic
 Global Class VLCMediaPlayer
 Inherits Canvas
```

## Remarks
This class provides a convenient Canvas-based control that contains a [VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer) instance. Video output will respect the dimensions of the Canvas, completely obscuring it.

### Basic use
Drop an instance of the VLCMediaPlayer control onto your window, then use the [`Media`](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.Media) property to specify the media file or URL to be played. `Media` accepts a FolderItem or a String containing the fully-qualified URL. Then use the Play, Pause, and Stop methods to control the playback.

### Player backdrop
The parts of the player control which are outside of the video's screen dimensions may tear and the background color of the parent window/control will bleed-through. For best results, place the VLCMediaPlayer control on a window, ContainerControl, Rectangle control, etc. with a black backdrop. See the demo window in the project for an example.

## Event Definitions
* [ChangedState](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.ChangedState)

## Methods
* [Pause](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.Pause)
* [Play](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.Play)
* [Stop](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.Stop)

## Properties
* [AspectRatio As String](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.AspectRatio)
* [AudioTracks As libvlc.Meta.AudioTrackList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.AudioTracks)
* [CanPause As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.CanPause)
* [CanPlay As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.CanPlay)
* [CanSeek As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.CanSeek)
* [CaptureKeyBoard As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.CaptureKeyBoard)
* [CaptureMouse As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.CaptureMouse)
* [Deinterlace As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.Deinterlace)
* [CurrentState As libvlc.PlayerState](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayerState)
* [Equalizer As libvlc.Equalizer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.Equalizer)
* [HasAudio As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.HasAudio)
* [HasSubtitles As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.HasSubtitles)
* [HasVideo As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.HasVideo)
* [IsPlaying As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.IsPlaying)
* [LengthMS As Int64](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.LengthMS)
* [Media As libvlc.Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.Media)
* [Muted As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.Muted)
* [Position As Single](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.Position)
* [Scale As Single](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.Scale)
* [Speed As Single](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.Speed)	
* [Subtitles As libvlc.Meta.SubtitlesTrackList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.Subtitles)
* [TimeMS As Int64](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.TimeMS)
* [TruePlayer As VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.TruePlayer)
* [VideoTracks As libvlc.Meta.VideoTrackList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.VideoTracks)
* [Volume As Integer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.Volume)

## See also
* [VLCPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer)
