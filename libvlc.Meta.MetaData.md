# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[Meta](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta).MetaData

## Class Declaration
```realbasic
 Protected Class MetaData
```

## Remarks
This class provides a Dictionary-like interface for reading/editing the metadata embedded within a media file (e.g. IDv3 tags in an MP3). Refer to the `libvlc.MetaDataType` enum for a list of possible meta data types.

If you edit any tags then you MUST call the Flush method to save your changes.

## Methods
* [Constructor](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.MetaData.Constructor)
* [Flush](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.MetaData.Flush)
* [HasKey](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.MetaData.HasKey)
* [Lookup](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.MetaData.Lookup)
* [Value](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.MetaData.Value)

## See also
* [VLCPlayer.MetaData](https://github.com/charonn0/RB-libvlc/wiki/libvlc.VLCPlayer.MetaData)