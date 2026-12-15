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
- Five voice types (soprano, mezzo, tenor, baritone, bass). Each vowel's fR1 comes from Kenneth Bozeman's chart of approximate first formant locations: fR1 is set an octave above the pair of notes where the chart shows the voice turning from open to close
- Five resonances, with fR1 tracking options (fixed, track H1, track H2, close timbre) and a singer's formant cluster control
- Hear the resonances: play only the part of the sound around fR1, fR2, the singer's formant cluster (SFC) or any mix of them (band-pass), or notch those parts out, with separate widths for fR1 and fR2
- Register (chest to head), decay, vibrato rate and extent
- Preloaded patterns, including the Bozeman scale (5 6 7 6 5 4 3 2 1)

Made in the tradition of MADDE, Svante Granqvist's formant synthesizer.

The open, close, and whoop timbre framework, the way the readout labels it, and the fR1 values for the five voice types come from Kenneth Bozeman's work on acoustic registration. fR2 and the unclustered higher resonances are teaching approximations. The singer's formant cluster moves with the voice type, after Sundberg (2001). The Close timbre rules, the Modify front vowels rate, and the default filter widths were set by ear.

References (full list with what each is used for is at the bottom of the page):

- Bozeman KW (2013). Practical Vocal Acoustics: Pedagogic Applications for Teachers and Singers. Pendragon Press. (Open, close, and whoop timbre; F1 tracking H1 by vowel opening, p. 30; the chart "Approximate First Formant Locations, with Turning/Closing Pitches Below," which sets fR1 for the five voice types.)
- Bozeman K (2021). Kinesthetic Voice Pedagogy 2: Motivating Acoustic Efficiency (expanded ed.). Inside View Press. (The acoustic registration framework.)
- Bozeman K (2025). Practical Vocal Acoustics: Pedagogic Applications for Teachers and Singers (2nd ed.). Bloomsbury Academic.
- Bristow-Johnson R (2021). Audio EQ Cookbook. W3C Working Group Note. https://www.w3.org/TR/audio-eq-cookbook/ (Filter formulas for Hear the resonances.)
- Fant G, Liljencrants J, Lin Q (1985). A four-parameter model of glottal flow. STL-QPSR 26(4):1-13. (The glottal pulse source.)
- Granqvist S (n.d.). Madde [computer software]. Tolvan Data. https://www.tolvan.com (The synthesizer this lab follows in spirit; no code taken.)
- Müller M, Wang Z, Caffier F, Caffier PP (2022). New objective timbre parameters for classification of voice type and fach in professional opera singers. Scientific Reports 12:17921. https://doi.org/10.1038/s41598-022-22821-w (Voice-type order of the singer's formant.)
- Sundberg J (2001). Level and center frequency of the singer's formant. Journal of Voice 15(2):176-186. https://doi.org/10.1016/S0892-1997(01)00019-4 (Singer's formant center by voice type: bass 2.42, baritone 2.55, tenor 2.84, alto about 3 kHz, from long-term average spectra of commercial recordings.)

Open `index.html` in Chrome, or visit the live page through GitHub Pages.

## License

© 2026 Chadley Ballantyne. Free and open source under the [GNU General Public License v3](LICENSE). You may use, share, and adapt this lab. Any version you share must keep the visible credit (© 2026 Chadley Ballantyne · ChadleyBallantyne.com, with a link to the original) and stay under the same license. See [NOTICE.md](NOTICE.md) for the full terms. Built with Claude.
