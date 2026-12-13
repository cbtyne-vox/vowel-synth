# Vowel Synth Lab

A browser-based vowel synthesizer for teaching acoustic registration (open, close and whoop timbres) in voice pedagogy, made by Chadley Ballantyne, Stetson University.

![Demo of the Vowel Synth Lab](demo.gif)

*Demo: changing vowels, then the scale player. Watch the label switch between open, close and whoop as H1 and H2 cross fR1. No sound in the GIF.*

## Demo videos (with sound)

Short clips recorded from the lab itself, with its own sound:

- [Vowels at one pitch](demos/vowels.mp4): [i], [e], [a], [o], [u] on C4, with the spectrum.
- [Scale player](demos/scale.mp4): an octave scale on [o], with the label moving through open, close, and whoop.
- [Soprano, [a], Track H1](demos/soprano-ah-tracking-whoop.mp4): octave scale from C5; fR1 follows H1 into whoop.
- [Baritone, [ɛ], Close timbre](demos/baritone-eh-close-timbre.mp4): octave scale from A3; open, then close, with fR1 tracking between H1 and H2 from F4.

It shows harmonics and vocal-tract resonances on a piano keyboard, a grand staff, a spectrum and a waveform, so students can see H1 and H2 cross fR1 while they hear the timbre change.

- Source: Liljencrants-Fant glottal flow model, or the closure transient alone
- Five resonances, with fR1 tracking options (fixed, track H1, track H2) and a singer's formant cluster control
- Register (chest to head), decay, vibrato rate and extent
- Preloaded patterns, including the Bozeman scale (5 6 7 6 5 4 3 2 1)

Made in the tradition of MADDE, Svante Granqvist's formant synthesizer.

The open, close, and whoop timbre framework, and the way the readout labels it, come from Kenneth Bozeman's work on acoustic registration: *Practical Vocal Acoustics: Pedagogic Applications for Teachers and Singers* (Pendragon Press, 2013; 2nd ed., Bloomsbury Academic, 2025) and *Kinesthetic Voice Pedagogy 2: Motivating Acoustic Efficiency* (Inside View Press, 2021).

Open `index.html` in Chrome, or visit the live page through GitHub Pages.

## License

© 2026 Chadley Ballantyne. Free and open source under the [GNU General Public License v3](LICENSE). You may use, share, and adapt this lab. Any version you share must keep the visible credit (© 2026 Chadley Ballantyne · ChadleyBallantyne.com, with a link to the original) and stay under the same license. See [NOTICE.md](NOTICE.md) for the full terms. Built with Claude.
