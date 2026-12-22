# Meter

A vertical LED meter, stereo or mono, with a dB scale, peak hold and a CLIP LED.

- Provide the level per channel in dBFS and the peak; 30 segments of 2 dB between −60 and 0.
- Colors on `meter-well` (dark in both themes): `meter-off` unlit, `meter-ok` below −12, `meter-hot` from −12 to −3, `meter-clip` above −3.
- The CLIP LED at the top stays lit until clicked; the peak stays for 1.5 s. Below the meter, the peak value in an `Lcd`.
- Gain reduction: one channel in `meter-gr` that falls from the top, labelled GR.
- Horizontal mini meter (`hw-mini`) in track headers and in the transport.
- Update at 30 fps; with system animations off, show values only, with no animated falloff.
