# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium).Constructor

## Method signatures
```vbnet
 Protected Sub Constructor(FileDescriptor As Integer)
 Protected Sub Constructor(AddRef As libvlc.Medium)
 Sub Constructor(FromStream As Readable)
```

## Remarks
Creates a Medium object from the specified `FileDescriptor` or `Readable` stream, or duplicates the specified Medium object.

Use [Operator_Convert](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.Operator_Convert) to construct a `Medium` from a FolderItem or URL string.