# Tiefenlicht -- Light of the Deep

**English** · [Deutsch](README.de.md)

A demo by Hans Schnorrenberger, written in
[Drachenhauch](https://github.com/HasoSchno70/Drachenhauch): four and a half
minutes of trance to dream to. The journey starts on a moonlit sea, dives
down to the jellyfish, passes through a shoal of five thousand fish to a
singing whale, breaks through the surface with it into the starry sky and
ends over a glowing meadow in the morning light. Every sound and every
picture is computed: the program contains no recorded sound and no image
file.

**▶ Watch it in your browser: https://hasoschno70.github.io/Tiefenlicht/**

Click once to start (browsers only play sound after a click), put on
headphones, ⛶ for full screen. The first load is about 20 MB.

![The whale among the stars](bilder/08_sterne.jpg)

## The journey

| | |
|---|---|
| ![Moonlit sea](bilder/01_mondmeer.jpg) | ![Diving](bilder/02_abtauchen.jpg) |
| **The moonlit sea** -- piano and pads, far away | **Diving** -- through light and bubbles, the first whale call, a muffled kick drum |
| ![Jellyfish](bilder/03_quallen.jpg) | ![The shoal](bilder/04_schwarm.jpg) |
| **Jellyfish** -- they swim to the beat while the bass comes in | **The shoal** -- the theme; five thousand fish form a vortex, a sphere, a double helix ... |
| ![A whale made of fish](bilder/05_fischwal.jpg) | ![The whale](bilder/06_wal.jpg) |
| ... **and a whale** | **The whale** -- the calm: piano, choir and whale song, then the climb |
| ![The leap](bilder/07_sprung.jpg) | ![The meadow](bilder/09_wiese.jpg) |
| **The leap** -- it bursts out of the sea in a cloud of spray and swims on into the sky | **The meadow** -- weightless, a meadow made of light |
| ![Morning](bilder/10_morgen.jpg) | ![The end](bilder/11_abspann.jpg) |
| **Morning** -- the theme over bright chords, three whales above the clouds | **The end** -- the piano alone, a last wave of the fluke in the moonlight |

## How it is made

* **Music:** F sharp minor, 130 beats per minute. The program computes every
  single sample itself: band-limited sawtooth swarms, gliding filters, a
  choir made of formants, piano and glass made of partials, a ping-pong echo,
  a hall of eight coupled delays, compressor and limiter -- a whole studio
  written in Drachenhauch.
* **Pictures:** every scene is a fragment shader. The whale is a formula: a
  distance field with a swimming wave, a supple back, beating fins and
  glowing markings. The fish are real 3D bodies in just two draw calls;
  where each one swims is computed anew for every frame.
* **Everything reads the notes:** the pictures do not listen to the music,
  they read the same score as the instruments -- when the kick drum hits,
  which note of the theme is sounding, when a whale calls.

## Browser and PC

On a PC the demo computes its music at the first start, on all processor
cores at once. A browser has neither the cores nor the machine code for that,
so this page brings the finished music along (`tiefenlicht.mp3`), written by
the same program. The pictures are computed live here as well; in the browser
the shoal has three thousand fish instead of five thousand, and scenes that
run too slowly lower their quality by themselves. Before the first picture the
browser compiles all scenes, which takes a few seconds.

The original for the PC is part of Drachenhauch:
[examples/tiefenlicht](https://github.com/HasoSchno70/Drachenhauch/tree/main/examples/tiefenlicht).

## What is in this repository

The browser version: the Drachenhauch runtime `dhrt` compiled to WebAssembly
(`dhrt.wasm`, `dhrt.js`, `dhrt.data` with the shaders), the music and the
source `program.dh`, which is compiled in the browser when the page starts.
To try it locally, serve the folder with any static web server, e.g.
`python -m http.server`, and open the page.

The licences of the libraries contained in `dhrt.wasm` are listed in
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

## License

Either [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), at your choice. The
libraries inside `dhrt.wasm` keep their own licences, see above.
