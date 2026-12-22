# Lcd

A backlit display for everything that is a number: position, BPM, dB, LUFS, inputs, clip names.

- Provide the text in `Share Tech Mono`: `xl` for the transport position, `lg` for BPM and loudness, regular for values, `sm` for inputs and scales.
- Colors: `lcd` fill, `lcd-ink` digits, `bezel` frame, `well-inset` recess. In the dark theme it turns green on black, like a lit display.
- `stacked` with `kv` rows for lists of values (master loudness).
- The model codes HH-01 and CK-16 are `hw-chip` (`ink` fill) and `hw-chip accent` (`accent` fill), not displays.
- No long labels inside the display: words go outside, in `silkscreen`.
