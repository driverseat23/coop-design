# coop-design

The shared design system of **Henhouse** (DAW, HH-01) and **Chanticleer** (drum machine, CK-16), direction "Hardware". Both apps take their colors, type, sizes, marks and component rules from this repository.

## Contents

- `DESIGN.md`: the brand book. Themes (Light, Dark, System), color, type, shapes, sizes, states, meters, icons, Chanticleer's modes, JUCE notes.
- `components/`: one guideline per component (Key, Lcd, Knob, Fader, Switch, Meter, ChannelStrip, Master, Transport, Track, Pad, StepRow) and the three reference screens.
- `tokens.json`: every color per theme, type styles, spacing, radii, shadows and control sizes. The single source for the shared C++ header and LookAndFeel.
- `fonts/`: Barlow, Barlow Condensed and Share Tech Mono (SIL Open Font License; licences included).
- `assets/Logos/`, `assets/Icons/`: pixel marks and key-shaped app icons as SVG.
- `mockups/`: the component previews and screens as HTML pages. Open them in a browser; the screens have a working Light / Dark / System switch.

## Using it in a project

Add this repository to each app as a git submodule in a folder called `design/`, then add these lines to the project's `CLAUDE.md`:

    Visual design rules: @design/DESIGN.md
    Component guidelines are in design/components/ and HTML mockups in design/mockups/. Read the relevant ones before building UI.

To pick up design changes later, update the submodule in each app (`git submodule update --remote design`) and commit.
