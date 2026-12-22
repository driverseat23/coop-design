# Key

A key with a raised bottom edge: the basic control of both apps, from the transport to the M, S, R keys and dialogs.

- Provide a short UPPERCASE label (style `label`) or a 16 px icon with an `aria-label`, plus the state.
- States: normal (`key`, `ink` text), on `is-on` (`accent`, `on-key` text), pressed (no `key-cap`, 2 px lower), focus (`focus` ring), disabled (40%).
- Instrument key `is-inst`: set `--c` to an `inst-*` token (e.g. Chanticleer's mutes). Armed key `is-armed`: `rec-well` fill, `rec` border and LED.
- Sizes: standard `key-h`; small `sm` (`key-h-sm`) for M, S, R, with the touch area extended to `touch-min`.
- The REC key is the only one with red: a `rec` circle. While recording it becomes `is-armed`.
- Never use a key's color as decoration: it is always a state or an instrument.
- LEDs: `hw-led` off, `on` lit (`accent` with `led-glow`), `rec` armed.
- Classes: `hw-key`, `sm`, `is-on`, `is-inst`, `is-armed`, `is-pressed`, `is-focus`; `hw-led`, `hw-rec-dot`.
