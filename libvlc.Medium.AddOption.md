# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium).AddOption

## Method signature
```realbasic
 Sub AddOption(Options As String, Flags As UInt32 = 0)
```

## Remarks
This method is used to apply advanced reading/streaming options to a single Medium object. These are VLC command-line options that change what libvlc will do when the Medium is played with a VLCPlayer. These options can, for example, transcode media from one format to another and then write output into a file instead of playing the media to the user.

## Example
This example creates a Medium from an ogg/vorbis audio file, and then uses `AddOption` to instruct libvlc to transcode the audio stream into an MP3 file rather than playback normally:

```realbasic
  Dim m As libvlc.Medium = GetFolderItem("C:\example\music.ogg")
  m.AddOption(":sout=#transcode{acodec=mp3,ab=128,channels=2,samplerate=44100}:std{access=file,mux=raw,dst=""C:\example\music.mp3""}")
  Dim player As New VLCPlayer
  player.Media = m
  If Not player.Play() Then MsgBox("Unable to transcode!")
  Do Until Not player.IsPlaying
    App.YieldToNextThread
  Loop
```
## See also
* [Advanced streaming](https://wiki.videolan.org/Documentation:Streaming_HowTo/Advanced_Streaming_Using_the_Command_Line/) in the libvlc documentation
* [libvlc_media_add_option](https://www.videolan.org/developers/vlc/doc/doxygen/html/group__libvlc__media.html#ga39511e64baa7c1fdbf89eddc88bf9e15) in the libvlc documentation
* [libvlc_media_add_option_flag](https://www.videolan.org/developers/vlc/doc/doxygen/html/group__libvlc__media.html#ga96d5e0f418eecf74149057796160fd3a) in the libvlc documentation
