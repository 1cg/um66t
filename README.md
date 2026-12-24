# Virtual UM66T

Browser emulator for the UM66T melody chip. It plays a reconstructed melody ROM.

- Live: https://1cg.github.io/um66t/
- Paste a ROM dump into the text box. It loads and plays at once.
- Word = 6 bits: 4-bit pitch code + 2-bit duration (00 = eighth, 01 = quarter, 10 = half). Pitch code 0001 = start/loop.
- Tone: square wave at f = 32768 / N, rendered one sample per clock tick.

ROM data: reconstruction based on Ken Shirriff, "Reverse-engineering a tiny 1980s chip that plays Christmas tunes".
