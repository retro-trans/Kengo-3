English translation of **Kengo 3** for PlayStation 2, for the original Japanese release (**SLPM-65700**).

v0.8.0 is the first public patch for this repository. It packages the cumulative translation from local build 0.1.278.

### Apply

Use DeltaPatcher or xdelta3 with your own unpacked Japanese disc image. Keep source checksum verification enabled.

| Your source image | Patch |
| --- | --- |
| Original Japanese disc, SLPM-65700 | Kengo3-English-v0.8.0.xdelta |

    xdelta3 -d -s "Kengou 3 (Japan).iso" Kengo3-English-v0.8.0.xdelta "Kengo 3 English v0.8.0.iso"

For manual patching from a CHD, extract it to ISO first. **Boot the patched image fresh and load an in-game memory-card save.** Emulator save states can retain parts of the previous build.

### What’s included

- **Story and menus.** English targets cover indexed ordinary dialogue, choices and speaker labels. The build also includes English menu text, Progress headings, the title-screen logo, 170 Combo captions and 21 staff-credit cards.
- **Story setup and training.** Fresh Story games start with a Latin-letter name and keyboard. Guardian displays receive selected English names. Break Practice uses shorter instructions with its original controller symbols and page structure.
- **Interface and combat.** The patch includes spacing and fit fixes for Select Form, Home equipment, combat cues, Job Broker reward displays and save details.

### Validation and testing status

Offline checks covered the rebuilt archive, disc layout and translated event branches. The patch was decoded from the exact Japanese ISO and verified against the complete target SHA-256. The manifest and checksums identify both images and the patch.

Some alternate text paths, scenery captions and name readings still need review. In-game rendering in this build, a full playthrough and physical PS2 operation remain unverified.

### Downloads and source

The release includes an xdelta patch, checksums, instructions and a build manifest. The repository tag identifies the documentation snapshot. Use the patch asset with the specified Japanese ISO.

### Translation and acknowledgements

The English was drafted with language models and edited for accuracy, consistency and fit. Bug reports, proofreading and playtesting are welcome through [GitHub Issues](https://github.com/retro-trans/Kengo-3/issues).
