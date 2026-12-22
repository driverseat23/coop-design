# Henhouse + Chanticleer — design system

The shared visual system of **Henhouse** (the DAW, model code HH-01) and **Chanticleer** (the drum machine, model code CK-16). Direction "Hardware": an 80s drum machine and a cassette multitrack. Warm grey chassis, keys with a raised bottom edge, LCD displays, silkscreened labels, and marks drawn in pixels on a 12×12 grid, the same grid as the sequencer steps. Both apps use the same tokens, the same components and a single JUCE LookAndFeel.

## Themes: light, dark, follow the system

- Give both apps the setting **Appearance: Light / Dark / System** (component `Switch`), with **System** as the default.
- `light` (Putty) and `dark` (Graphite) are the two token themes. System is not a third theme: it picks `light` or `dark` by following the Windows app mode, and switches live when the user changes it.
- These change between themes: `chassis`, `panel`, `well`, `well-line`, `line`, `edge`, `bezel`, `ink`, `ink-muted`, `key`, `key-hover`, `select`, `accent-text`, `playhead`, `rec`, `rec-well`, `led-off`, `lcd`, `lcd-ink`, `focus` and the shadows.
- These do not change: `accent`, `on-key`, every `inst-*` and the meter colors. Coloured keys are plastic: they look the same with the lights on or off.
- Always put meters in a dark `meter-well`, in the light theme too, like the meter bridge of a mixing desk.
- Chanticleer as a VST3 plugin inside Henhouse follows its own setting (default System), so it usually matches the host.

## Color

- `chassis` is the window background and the transport bar; `panel` is for track headers, mixer strips, the master section and tabs; `well` is for recessed work areas (timeline, step editor), with `well-inset`.
- Text: `ink` for primary text, `ink-muted` for silkscreened labels and secondary text. On any solid fill (`accent`, `inst-*`) text is `on-key`, never white.
- `accent` (yolk) means "on": active key, active step, loop, queued section, knob value arc. Use it as a fill on keys; for yolk-toned text use `accent-text`. Selected tracks and clips use `select`.
- `rec` means recording only: the REC key icon, the arm LED, the border of the clip being recorded (with `rec-well` as its fill). Never for errors, warnings or decoration. Errors use text and an icon, not red.
- `playhead` is graphite in the light theme and yolk in the dark theme: yolk would not show on a light `well`.
- Instruments have fixed colors, the same in both apps: `inst-kick`, `inst-snare`, `inst-cymbal`, `inst-perc` for drums; `inst-bass`, `inst-guitar`, `inst-keys`, `inst-brass`, `inst-vox`, `inst-fx` for everything else. A Chanticleer pad and the matching track or stem in Henhouse have the same color.
- When Chanticleer exports stems it writes the instrument into the file name (`kick_verse.wav`); Henhouse assigns the color by reading the name. A color the user picks by hand always wins.
- The kick is orange, not yellow: yolk is reserved for the "on" state.

## Typography

- Three families, all under the OFL license; the files and licenses are in `fonts/`. Embed them in the executable (JUCE BinaryData): Chanticleer must stay a portable .exe.
- `Barlow Condensed` (styles `wordmark`, `heading`, `label`, `pad`, `silkscreen`): everything that would be silkscreened on hardware. Always UPPERCASE, with the style's letter spacing.
- `Barlow` (styles `body`, `body-strong`, `small`): menus, dialogs, help, status bar. Sentence case.
- `Share Tech Mono` (styles `lcd-xl`, `lcd-lg`, `lcd-md`, `lcd-sm`): numbers and text that live in a display, i.e. position, BPM, dB, LUFS, clip names, bar numbers, model codes.
- Interface text is in English. Short, machine-like labels: REC, PLAY, MUTE, SOLO, PAN, CEILING, EXPORT. No emoji, no exclamation marks.

## Form and material

- Keys: `key` with an `edge` border, `radius-md`, `key-cap` shadow (the raised bottom edge). Pressed: no shadow and 2 px lower. On: `accent` fill, `on-key` text.
- Pads: `inst-*` color, `radius-md`, `pad-cap` shadow. The pad that is playing gets a 3 px `ink` ring and a white LED.
- Panels `radius-lg`; clips, displays and model-code chips `radius-sm`; LEDs and knobs `radius-round`.
- No gradients, gloss or drop shadows: only the key edge (`key-cap`, `pad-cap`) and the recess of wells (`well-inset`).
- LEDs: solid 8 px circles; off `led-off`, on `accent` with `led-glow`, armed `rec`.

## Sizes

- 4 px grid (`space-1` … `space-8`). Every touchable control is at least `touch-min`: the laptop has a touch screen.
- Keys are `key-h` tall; the M, S, R keys in tracks and strips are `key-h-sm`, with the touch area extended to `touch-min`.
- Tracks are `track-h` tall with a `track-header-w` header; mixer strips are `strip-w` wide; pads are `pad-h` tall in Play and `pad-junior` squares in Junior.

## States

- Keyboard focus: a 2 px `focus` ring, 2 px away, on every control.
- Hover: `key-hover`. Disabled: 40% opacity, no hover.
- Selected track, strip or clip: `select` fill. Muted track: M key on and clips at 40%. Armed track: R key with `rec-well` and a `rec` LED.

## Meters

- Vertical LED segments from −60 to 0 dBFS, 2 dB per segment. `meter-ok` below −12, `meter-hot` from −12 to −3, `meter-clip` above −3. Color is not the only cue: the zone follows the height, and the CLIP LED has its own label.
- The peak stays lit for 1.5 s; the CLIP LED stays lit until clicked. Below the meter, the peak value in `lcd-md`.
- Master: stereo meter, loudness in LUFS (integrated and short-term), true peak in dBTP, and the limiter's gain reduction in `meter-gr`, falling from the top.
- Update meters at 30 fps. If "Show animations" is off in Windows, no animated falloff: values only.

## Iconography

- 12×12 pixel marks in `assets/Logos`: the little house (Henhouse), the rooster (Chanticleer) and the weathervane, the rooster on the roof, when they work together. Use `-on-dark` on dark backgrounds.
- App icons in `assets/Icons`: a graphite key for Henhouse, a yolk key for Chanticleer. At 16 px every square lands on one screen pixel.
- Transport icons: solid geometric shapes (triangle, square, circle) drawn on 16 px; loop is a 1.6 px stroke.
- Junior mode pictograms: 12×12 pixels in `on-key`, centered on the pad.

## Chanticleer modes

- Junior: 8 giant `pad-junior` pads with a pictogram and a sound word (BOOM, CLAP, TSS, DING); no controls that delete; exit by holding the lock for 3 s.
- Play: 4×4 `pad-h` pads, sections, HOLD FILL, effects XY pad, mutes, tap tempo.
- Studio: step editor (`StepRow`), song lane, pad editor, mixer.

## In JUCE

- `tokens.json` is the single source: it generates a C++ header with per-theme colors and sizes, used by one `LookAndFeel` shared by both apps.
- On a theme change, set the colors and call `sendLookAndFeelChange()` on the main window.
- For System, read the Windows mode (JUCE offers `Desktop::isDarkModeActive()` and a listener for changes): check in Phase 0 that it works on your version of Windows.
- Load marks and icons as `Drawable` from the SVGs; generate the executable's .ico icons from them too.
