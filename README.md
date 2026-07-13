# covscript-zip

ZIP file support for Covariant Script, based on miniz.

## Dependencies

- [Covariant Script](https://github.com/covscript/covscript)

## Build

```bash
mkdir build && cd build
cmake ..
cmake --build .
```

## API

### zip namespace

| Method | Description |
|--------|-------------|
| `open(path, mode)` | Open a ZIP file (mode: read/write/append) |
| `extract(zip, entry, dest)` | Extract an entry to destination path |
| `entries(zip)` | List entries in the archive |

### entry

| Property | Description |
|----------|-------------|
| `name` | Entry filename |
| `is_dir` | Whether entry is a directory |
| `size` | Uncompressed size |
| `crc32` | CRC32 checksum |

## License

Apache License 2.0 — see [LICENSE](./LICENSE)
