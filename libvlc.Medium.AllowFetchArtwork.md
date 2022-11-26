# [libvlc](https://github.com/charonn0/RB-libvlc/wiki/libvlc).[Medium](https://github.com/charonn0/RB-libvlc/wiki/libvlc.Medium).AllowFetchArtwork

## Property declaration
```realbasic
 Dim AllowFetchArtwork As Boolean
```

## Remarks
The `Artwork` property is typically, but not necessarily, fetched from a `file:///` URL that refers to the local system. Set this property to `False` to disallow fetching the album artwork from network URLs, such as `http://`. By default network fetching is allowed; change the `Medium.FETCH_ARTWORK_FROM_NETWORK_DEFAULT` constant to change the default behavior.
