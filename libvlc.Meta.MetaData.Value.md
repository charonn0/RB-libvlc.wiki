# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[Meta](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta).[MetaData](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Meta.MetaData).Value

## Method signatures
```realbasic
 Function Value(Type As libvlc.Meta.MetaDataType) As String
 Sub Value(Type As libvlc.Meta.MetaDataType, Assigns NewValue As String)
 ```

## Remarks
Reads/writes the value of the meta data field. If you write to a value then you must call the Flush method.