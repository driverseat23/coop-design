# Switch

A segmented selector for mutually exclusive choices: Appearance, Chanticleer's mode, pattern.

- Provide 2 to 5 short options; the active one has `accent` with `on-key` text, the others `key`.
- Every segment is `touch-min` tall. The group has an `aria-label`, and the active segment `aria-pressed`.
- **Appearance: Light / Dark / System** is in both apps, with System as the default: System follows the Windows app mode and changes with it.
- Junior / Play / Studio is Chanticleer's mode selector; leaving Junior requires holding the lock for 3 s.
