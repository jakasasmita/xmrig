# XMRig Portable for Termux (ARM 32-bit)

Portable static build of [XMRig](https://github.com/xmrig/xmrig) 6.27.0
for Android/Termux on ARMv8l 32-bit devices.

Built with clang 21.1.8, libuv 1.48.0, OpenSSL 3.3.2 and hwloc 3.0.0.
No extra packages needed, just download and run.

## Download

Clone this repo, or get the binary from the
[releases page](https://github.com/jakasasmita/xmrig/releases/tag/6.27).

Keep `xmrig` and `libc++_shared.so` together in the same folder,
the binary needs that library next to it.

## Usage

    chmod +x xmrig
    ./xmrig -o POOL:PORT -u WALLET -p x --coin monero --donate-level=0 --randomx-mode=light --no-huge-pages --threads=4

Replace POOL:PORT and WALLET with your pool and wallet address.
Light mode is recommended on phones, fast mode needs a 2 GB dataset
that most 32-bit devices cannot allocate.

## Donations

<a href="https://paypal.me/oshietekure"><img src="https://img.shields.io/badge/Donate-PayPal-blue?style=for-the-badge&logo=paypal" width="220"></a>

## Credits

- [XMRig](https://github.com/xmrig/xmrig) developers
- Termux ARM32 portable build by jakasasmita

## License

GPL-3.0, same as upstream XMRig.
