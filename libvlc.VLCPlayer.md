# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).VLCPlayer

## Class Declaration
```vbnet
 Global Class VLCPlayer
 Inherits VLCInstance
```

## Remarks
This class wraps the [Media Player API](https://www.videolan.org/developers/vlc/doc/doxygen/html/group__libvlc__media__player.html). All playback is ultimately performed by a VLCPlayer instance, which can be accessed by calling the `TruePlayer` method on the appropriate class (e.g. [VLCMediaPlayer.TruePlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer.TruePlayer), [ListPlayer.TruePlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.PlayLists.ListPlayer.TruePlayer))

There is no GUI shown unless you attempt to play a video. Call [EmbedWithin](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.EmbedWithin) to embed the video output in any window or control. Playing a video without embedding the player will display the output in a new window.

Media playback occurs asynchronously on a separate (OS-level) thread.

### Basic use
Create a new instance, then use the [`Media`](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.Media) method to specify the media file or URL to be played. `Media` accepts a FolderItem or String containing a fully-qualified URL.

Playback occurs asynchronously on a separate thread. This example uses a loop to detect when the player has stopped playing (due to error, end of file, or Stop command):

```vbnet
  Dim player As New VLCPlayer
  player.Media = GetOpenFolderItem(MediaFileTypes.All)
  player.Play
  Do
    Select Case player.CurrentState
    Case libvlc.PlayerState.ENDED, libvlc.PlayerState.STOPPING, libvlc.PlayerState.ERROR
      Exit Do
    Else
      App.SleepCurrentThread(200)
    End Select
  Loop
```

## Event Definitions
* [ChangedState](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.ChangedState)
* [VLCLog](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.VLCLog)

## Methods
* [AddInterface](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.AddInterface)
* [~~AudioTrack~~](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.AudioTrack)
* [~~AudioTrackCount~~](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.AudioTrackCount)
* [~~AudioTrackDescription~~](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.AudioTrackDescription)
* [~~AudioTrackID~~](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.AudioTrackID)
* [~~AudioTrackIndex~~](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.AudioTrackIndex)
* [Constructor](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.Constructor)
* [EmbeddedWithin](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.EmbeddedWithin)
* [EmbedWithin](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.EmbedWithin)
* [GetCursorXY](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.GetCursorXY)
* [GetVideoDimensions](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.GetVideoDimensions)
* [Media](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.Media)
* [NavigateMenu](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.NavigateMenu)
* [NextFrame](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.NextFrame)
* [Operator_Compare](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.Operator_Compare)
* [Pause](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.Pause)
* [Play](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.Play)
* [Resume](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.Resume)
* [SetAudioOutput](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.SetAudioOutput)
* [SetSubtitleFile](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.SetSubtitleFile)
* [Stop](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.Stop)
* [~~SubtitleCount~~](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.SubtitleCount)
* [~~SubtitleIndex~~](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.SubtitleIndex)
* [Subtitles](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.Subtitles)
* [TakeSnapshot](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.TakeSnapshot)
* [ToggleFullScreen](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.ToggleFullScreen)
* [ToggleTeletext](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.ToggleTeletext)
* [VideoAdjustment](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.VideoAdjustment)
* [~~VideoTrack~~](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.VideoTrack)
* [~~VideoTrackCount~~](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.VideoTrackCount)
* [~~VideoTrackDescription~~](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.VideoTrackDescription)
* [~~VideoTrackID~~](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.VideoTrackID)
* [~~VideoTrackIndex~~](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.VideoTrackIndex)

## Properties
* [AspectRatio As String](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.AspectRatio)
* [AudioTracks As libvlc.Meta.AudioTrackList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.AudioTracks)
* [CanPause As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.CanPause)
* [CanPlay As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.CanPlay)
* [CanSeek As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.CanSeek)
* [CaptureKeyboard As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.CaptureKeyboard)
* [CaptureMouse As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.CaptureMouse)
* [CurrentState As libvlc.PlayerState](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.CurrentState)
* [Equalizer As libvlc.Equalizer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.Equalizer)
* [Fullscreen As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.Fullscreen)
* [Handle As Ptr](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.Handle)
* [HasAudio As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.HasAudio)
* [HasSubtitles As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.HasSubtitles)
* [HasVideo As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.HasVideo)
* [IsPlaying As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.IsPlaying)
* [LengthMS As Int64](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.LengthMS)
* [MetaData As libvlc.Meta.MetaData](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.MetaData)
* [Muted As Boolean](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.Muted)
* [Position As Single](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.Position)
* [Scale As Single](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.Scale)
* [Speed As Single](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.Speed)
* [Subtitles As libvlc.Meta.SubtitlesTrackList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.Subtitles)
* [TimeMS As Int64](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.TimeMS)
* [VideoTracks As libvlc.Meta.VideoTrackList](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.VideoTracks)
* [Volume As Integer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.Volume)

## Shared Methods
* [AudioFilters](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.AudioFilters)
* [AudioOutputs](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.AudioOutputs)
* [Load](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.Load)
* [VideoFilters](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.VideoFilters)

## See also
* [VLCMediaPlayer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCMediaPlayer)
