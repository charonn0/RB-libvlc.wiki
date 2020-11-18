# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[Equalizer](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Equalizer).Amplification

## Method signatures
```vbnet
 Function Amplification(BandNumber As UInt32) As Single
 Sub Amplification(BandNumber As UInt32, Assigns NewAmplification As Single)
```
## Parameters
#### `Amplification(UInt32) As Single`
|Name|Type|Comment|
|----|----|-------|
|BandNumber|UInt32|The index of the frequency to query (the same parameter as with [Equalizer.GetBandFrequency](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Equalizer.GetBandFrequency)|

#### `Amplification(UInt32, Assigns NewAmplification As Single)`
|Name|Type|Comment|
|----|----|-------|
|BandNumber|UInt32|The index of the frequency to modify (the same parameter as with [Equalizer.GetBandFrequency](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Equalizer.GetBandFrequency)|
|NewAmplification|Single|The new amplification level for the frequency.|

## Return value
#### `Amplification(UInt32) As Single`
The current amplification level for the frequency, or [NaN](http://docs.xojo.com/Single#NaN_and_Infinity) if the the frequency is invalid.

## Remarks
Gets and sets the amplification for the specified frequency. Amplification values are in the range of `-20.0` to `+20.0` inclusive.