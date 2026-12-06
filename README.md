# trash

> [!WARNING]
>
> On macOS 15 or later, use the [built-in `/usr/bin/trash`][macos-trash].
>
> Trash is deprecated and will be archived soon.

[macos-trash]: https://keith.github.io/xcode-man-pages/trash.8.html

Safely move items to macOS trash asynchronously

## Install

With [brew](https://brew.sh/)

```console
$ brew tap arbourd/tap
$ brew install trash
```

Downloading the latest binary from [releases](https://github.com/arbourd/trash/releases).

## Usage

```console
$ trash example.file example-folder *.glob
```

## License

MIT
