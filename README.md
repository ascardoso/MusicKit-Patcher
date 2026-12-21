# MusicKit Patcher

A visual editor for building synthesizer voices from the unit generators of the NeXT MusicKit: oscillators, filters, delays, envelopes and noise. You wire blocks together, and the page writes the matching [Faust](https://faust.grame.fr) program.

## Open it

**[Open it in your browser](https://ascardoso.github.io/MusicKit-Patcher/)**. There is nothing to install. To use it offline, download the whole folder and double-click `index.html`. The other MusicKit programs are listed in [the MusicKit](https://github.com/ascardoso/MusicKit#try-it-in-your-browser).

Use a wide browser window. The side panels take 550 pixels, so it does not suit a phone.

## Use it

1. Pick a patch from **Examples**, or **New** for an empty one.
2. Click a block on the left to add it. Drag from an output to an input to connect them, and click a wire to delete it.
3. Click **Play** to hear the patch. It keeps playing while you change it.

Patches with a Note block play from the keyboard that appears, from your computer's letter keys (**Z** and **X** change octave), or from a MIDI keyboard in browsers that support MIDI, such as Chrome. Other patches sound straight away. Each Slider block gets a slider beside the keyboard.

Audio input is silent in the built-in player, and it plays the first two outputs only.

| Button | What you get |
| --- | --- |
| Save patch | A `.json` file that **Open…** reads back |
| Export .dsp | The patch alone. Keep `musickit_ugs.lib` beside it when you compile it |
| Export with library | The patch and the unit generators in one file |
| Faust IDE | The patch on faustide.grame.fr, for its diagrams and export formats. This sends the patch's code to that site |

## Files

- `index.html`: the whole editor, with its own copy of the library inside.
- `faust-compiler.js`: the Faust compiler, which **Play** needs. Keep it beside `index.html`.
- `tools/build-compiler.mjs`: rebuilds `faust-compiler.js` from a newer Faust release.
- `musickit_ugs.lib`: the 33 unit generators, for use in any Faust program. If you change it, change the `LIB` text in `index.html` too.

## About the unit generators

They are new versions in Faust, written from a description of what each one does, not from the NeXT source. They use floating point instead of the DSP56001's 24-bit arithmetic, so they sound similar to the originals but not identical. The MusicKit can't load these patches.

To play original scores through the original instruments, see [the MusicKit revival](https://github.com/ascardoso/MusicKit).

## License

MIT. See [LICENSE](LICENSE).

`faust-compiler.js` is the exception: it contains GRAME's [faustwasm](https://github.com/grame-cncm/faustwasm) under the GNU LGPL 2.1 or later. See [faust-compiler-LICENSE.txt](faust-compiler-LICENSE.txt).
