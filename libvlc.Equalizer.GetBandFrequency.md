# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[Equalizer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Equalizer).GetBandFrequency

## Method signature
```realbasic
 Shared Function GetBandFrequency(BandNumber As UInt32) As Single
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|BandNumber|UInt32|The index of the band to query.|

## Remarks
Gets the frequency of the band at `BandNumber`, in Hertz. The first index is zero; the last index is at [Equalizer.GetBandCount](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Equalizer.GetBandCount)`- 1`