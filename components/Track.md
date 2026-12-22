# Track

A Henhouse track row: header on the left (`track-header-w`), clip lane on the right, `track-h` tall.

- Header on `panel`: number on a colored key (`inst-*`), name in the `label` style, input and mini meter, small M, S, R keys.
- Lane on `well` with `well-line` bar lines. Clips on `inst-*` with a `clip-edge` border, name in `lcd-sm` and waveform in `wave-ink`; MIDI clips show their notes.
- States: selected `select`; muted, clips at 40%; armed, R `is-armed`; the clip being recorded has `rec-well`, a `rec` border and a `rec` waveform; a selected clip gets a `focus` ring.
- `playhead` cursor (graphite in the light theme, yolk in the dark theme) over the ruler and the tracks.
- Tracks that come from Chanticleer have CK-16 as their input and the pad's color.
