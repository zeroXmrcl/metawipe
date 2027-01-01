<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.png">
  <img src=".github/assets/banner-light.png" alt="metawipe" width="100%">
</picture>

## Features

- Removes EXIF (including GPS), XMP, IPTC, comments and timestamps
- `--verify` re-reads every output and fails if metadata is left or media data changed
- JPEG, PNG, WebP, GIF, MP4/MOV and simple PDFs
- No re-encoding: pixels and video frames stay byte-for-byte identical
- Zero dependencies, originals untouched unless you pass `--in-place`

## Quick start

```bash
pipx install git+https://github.com/zeroXmrcl/metawipe
metawipe inspect photo.jpg
metawipe --verify photo.jpg
```

The cleaned copy is written next to the original as `photo.clean.jpg`.

## Stack

Python 3.9+, standard library only

## License

[PolyForm Noncommercial 1.0.0](LICENSE), © zeroXmrcl
