# unique

`unique` is a simple tool that outputs the unique lines of its input.

The input can come from `stdin` or from a file. See [usage](#usage).

## Installation

### Use [Homebrew](https://brew.sh/)

```shell
brew install ro-tex/tap/unique
```

or

```
brew tap ro-tex/tap
brew install unique
```

### Build it yourself

You will need [Go](https://go.dev/) for this.

```shell
go install github.com/ro-tex/unique@latest
```

### Grab a binary

If you prefer a binary, you can download a Linux or Mac one from https://github.com/ro-tex/unique/releases.

## Usage

When no arguments are given, `unique` reads from the standard input.

```shell
echo " one\n one\n two\n one" | unique
```

Outputs:

```
 one
 two
```

To read from a file, use `-f`:

```shell
unique -f file.dat
```

This is equivalent to:

```shell
cat file.dat | unique
```

## Options

- `-f <path>`: Read input from a file instead of standard input.
- `-t`: Trim leading and trailing whitespace from each line before checking uniqueness. Output is also trimmed when this is enabled.
- `-ll <n>`: Set the read buffer size used for line processing, in bytes. Default: `104857600` (100 MiB). Values below `16` are ignored.
- `--version`: Print the version and commit hash, then exit.
