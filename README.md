# MusicKit Patcher

A visual editor for building synthesizer voices from the unit generators of the NeXT MusicKit: oscillators, filters, delays, envelopes and noise. You wire blocks together, and the page writes the matching [Faust](https://faust.grame.fr) program.

## Open it

Double-click `index.html`. There is nothing to install and no server to run.

Use a wide browser window. The side panels take 550 pixels, so it does not suit a phone.

## Use it

1. Pick a patch from **Examples**, or **New** for an empty one.
2. Click a block on the left to add it. Drag from an output to an input to connect them, and click a wire to delete it.
3. Click **Play in Faust IDE**, then **Run** on the page that opens, to hear the patch. Play notes from the computer keyboard, or from a MIDI keyboard in Chrome. The page makes no sound itself: it sends the patch's code to faustide.grame.fr. If a patch is too large to send, its code is copied for you to paste there. Everything else works offline.

| Button | What you get |
| --- | --- |
| Save patch | A `.json` file that **Open…** reads back |
| Export .dsp | The patch alone. Keep `musickit_ugs.lib` beside it when you compile it |
| Export with library | The patch and the unit generators in one file |

## Files

- `index.html`: the whole editor, with its own copy of the library inside.
- `musickit_ugs.lib`: the 33 unit generators, for use in any Faust program. If you change it, change the `LIB` text in `index.html` too.

## About the unit generators

They are new versions in Faust, written from a description of what each one does, not from the NeXT source. They use floating point instead of the DSP56001's 24-bit arithmetic, so they sound similar to the originals but not identical. The MusicKit can't load these patches.

To play original scores through the original instruments, see [the MusicKit revival](https://github.com/ascardoso/MusicKit).

## License

MIT. See [LICENSE](LICENSE).
