# Latest List — The Sunriders (100% Pure HTML5 Clone)

A 100% self-contained, zero-dependency HTML5 Canvas + Web Audio recreation of the 1988 Amiga OCS demo **"Latest List"** by **The Sunriders**, as featured on [scene.graphics/amiga/latest-list-the-sunriders](https://scene.graphics/amiga/latest-list-the-sunriders).

Reverse-engineered directly from the original PowerPacker-crunched Amiga executable (`SUNRIDERS-LatestList`):
- **Dual Playfield Amiga OCS (`352×280`, PAL 50 Hz)**
- **60-star 3D Rotating Starfield** with exact 97-step rotation choreography, 14-bit fixed-point sin/cos table, 7-level depth shading (`$fff`→`$555`), and exact 16-bit PRNG.
- **Copper-shaded `=SUNRIDERS=` Logo** (IFF ByteRun1 RLE unpacked) + **4px/frame Bottom Scroller** with per-scanline copper stripe cycling and exact pause codes.
- **Original SoundTracker 1.21 Music (`"bluesong"`)** with all 5 original 8-bit signed PCM samples (`koto`, `shamus`, `analogstring`, `woodblock`, `bassdrum3`).
