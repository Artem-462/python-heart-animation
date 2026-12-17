# Python Heart Animation

Animated parametric heart rendered on a pure Python Tkinter Canvas, paired with background audio playback on Windows via `winmm.dll`.

![Demo](preview.gif)

## Features

- Parametric heart outline and interior fill particles with fade-in and flicker
- Pure standard-library Tkinter Canvas rendering (no external GUI dependencies)
- Optional background MP3 playback on Windows via `ctypes` and `winmm.dll`
- Included `LoveYou.spec` for packaging with PyInstaller

## Quick Start

```bash
git clone https://github.com/Artem-462/python-heart-animation.git
cd python-heart-animation
python heart.py
```

Press `F11` to toggle fullscreen or `Esc` to exit. Background audio requires Windows (`winmm.dll`).

## Packaging (Optional)

```bash
pip install pyinstaller
pyinstaller LoveYou.spec
```

## License

Licensed under the [MIT License](LICENSE).
