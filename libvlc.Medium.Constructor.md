# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium).Constructor

## Method signatures
```vbnet
 Protected Sub Constructor(FileDescriptor As Integer)
 Protected Sub Constructor(AddRef As libvlc.Medium)
 Sub Constructor(FromStream As Readable)
```

## Remarks
Creates a Medium object from the specified `FileDescriptor` or `Readable` object (see below), or duplicates the specified Medium object.

Use [Operator_Convert](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium.Operator_Convert) to construct a `Medium` from a FolderItem or URL string.

## `Constructor(Readable)`
libvlc 3.0 added the ability for applications to load media directly from memory. The `Readable` parameter should refer to the object from which the raw media data will be read. Unfortunately, **_because playback occurs on a separate preemptive thread this feature cannot be used safely in a Xojo application_**. _caveat implementor_.

This allows `Medium` instances to be created from anything that is (or can be turned into) a `Readable` object:

### Using a `MemoryBlock`

```vbnet
  Dim data As MemoryBlock = GetTheDataSomeHow()
  Dim bs As New BinaryStream(mb)
  Dim m As New libvlc.Medium(bs)
```

### Using a `FolderItem`

```vbnet
  Dim bs As BinaryStream = BinaryStream.Open(GetOpenFolderItem(""))
  Dim m As New libvlc.Medium(bs)
```

### Using the `StandardInputStream`
```vbnet
  Dim m As New libvlc.Medium(StdIn)
```

Note: Seeking within the media is only available when you pass a BinaryStream; other implementors of `Readable` will not be seekable.