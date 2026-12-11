# Installing the Light Fantasy English translation (v1.1)

The download contains only the changes to the game, not the game.
You need your own ROM of **Light Fantasy (Japan)**.

## What you need

- An unmodified ROM of Light Fantasy (Japan) for the Super Famicom. It must
  match the [No-Intro](https://datomatic.no-intro.org/) entry
  `Light Fantasy (Japan)` exactly:

  | | |
  |---|---|
  | File name in No-Intro | `Light Fantasy (Japan).sfc` |
  | Size | 1,048,576 bytes |
  | CRC32 | `17BBF914` |
  | MD5 | `25ecb915971a5ab74f0e872d431db5c4` |
  | SHA-1 | `7c4be5b562695e737ea614ec375b6b3d0d5dd7b0` |

  The file name does not matter. The checksums do.
- A BPS patcher: [Floating IPS (Flips)](https://github.com/Alcaro/Flips/releases),
  or the web-based [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/).
- A Super Famicom / SNES emulator.

## What is in the zip

| File | What it is |
|---|---|
| `LightFantasy-EN-v1.1.bps` | The patch |
| `README.txt` | The release notes |

## Check your ROM first

**Size.** If your file is 1,049,088 bytes instead of 1,048,576, it has a 512-byte
copier header at the start (common with old `.smc` files). The patch needs a ROM
without it. Rom Patcher JS has a "remove header" option, or use a header tool to
strip the first 512 bytes.

**Checksum.** On Windows, open PowerShell in the ROM's folder:

```
Get-FileHash "Light Fantasy (Japan).sfc" -Algorithm SHA1
```

On macOS or Linux:

```
shasum "Light Fantasy (Japan).sfc"
```

The result must be `7c4be5b562695e737ea614ec375b6b3d0d5dd7b0`.

You do not strictly have to do this by hand: a BPS patch stores the CRC32 of the
ROM it was made for, and the patcher refuses a file that does not match.

## How to apply

### With Flips

1. Open Flips and choose **Apply Patch**.
2. Select `LightFantasy-EN-v1.1.bps`.
3. Select your `Light Fantasy (Japan).sfc`.
4. Choose a name for the patched ROM, for example `Light Fantasy (English).sfc`.

Your original file is left as it is.

### With Rom Patcher JS

1. **ROM file** = your `Light Fantasy (Japan).sfc`
2. **Patch file** = `LightFantasy-EN-v1.1.bps`
3. **Apply patch**, and save the file it gives you.

### With the command line

```
flips --apply LightFantasy-EN-v1.1.bps "Light Fantasy (Japan).sfc" "Light Fantasy (English).sfc"
```

## Check the result

The patched ROM is 2,097,152 bytes:

| | |
|---|---|
| CRC32 | `3D3D2C73` |
| MD5 | `569564a83916aa6ac9d966842b692d43` |
| SHA-1 | `05ab437de73af72aae32c2452d8b3d2bd003b22e` |

## After patching

Start a new game. A save state made on the Japanese
game can show wrong text or wrong menu letters. In-game saves are not affected.

## Tested on

Mesen 2.1.1. Not tested on other emulators or on real hardware.
