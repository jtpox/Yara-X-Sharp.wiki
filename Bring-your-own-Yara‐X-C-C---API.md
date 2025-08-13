As of version `1.0.2`, the library will include:
- `yara_x_capi.dll` for Windows x64
- `libyara_x_capi.so` for Linux x64

Mac OSX binaries are not included because I don't own any Macbooks.

If you do not trust the CAPIs that are included, you are free to compile your own. The steps below will help.

# Compiling Yara-X C/C++ API
Clone the Yara-X repository and change its branch to whichever supported version, I will use `v1.4.0` as an example.
```bash
git clone https://github.com/VirusTotal/yara-x.git
cd yara-x
git checkout v1.4.0
```

Install compile dependencies for Cargo. Then build the C/C++ API with an OS and architecture target in mind.
```bash
cargo install cargo-c
cargo cbuild --profile release-lto --target <target>
```
There are a few options for `<target>`
- Windows x64: `x86_64-pc-windows-msvc`
- Linux x64: `x86_64-unknown-linux-gnu`
- Linux ARM: `aarch64-unknown-linux-gnu`
- MacOS x64: `x86_64-apple-darwin`
- MacOS ARM: `aarch64-apple-darwin`

The binaries will be compiled to `target/<target>/release-lto/`.

Copy the C/C++ API binary into your project output folder.