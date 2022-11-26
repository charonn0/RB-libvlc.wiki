# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[Equalizer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Equalizer).Constructor

## Method signatures
```realbasic
 Sub Constructor()
 Sub Constructor(CopyFrequencies As libvlc.Equalizer)
 Protected Sub Constructor(Preset As UInt32)
```

## Parameters
#### `Constructor(Equalizer)`
|Name|Type|Comment|
|----|----|-------|
|CopyFrequencies|`Equalizer`|An instance of `Equalizer` to be duplicated.|

## Remarks
Creates a new instance of Equalizer. Pass an existing Equalizer to create a duplicate instance. 