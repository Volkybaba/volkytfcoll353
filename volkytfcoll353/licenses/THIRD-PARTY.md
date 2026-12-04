Third-party components bundled with this port
================================================

- OpenTIE (reimplementation of Star Wars: TIE Fighter) — GPLv3
  See OpenTIE-LICENSE. Source: https://github.com/elyosh/OpenTIE
  Volkyport fork (main branch — this port's source): https://github.com/Volkybaba/OpenTIE/tree/main
- aeron (rendering/input framework used by OpenTIE) — GPLv3
  See aeron-LICENSE. Source: https://github.com/elyosh/aeron
  Volkyport fork (opentie branch — this port's aeron): https://github.com/Volkybaba/Aeron/tree/opentie
- SDL3 (libSDL3.so.0) — zlib license
  https://github.com/libsdl-org/SDL
- FFmpeg libraries (libavcodec.so.61, libavformat.so.61, libavutil.so.59, libswresample.so.5) — LGPL 2.1+
  Required by the binary; provided by the system (FFmpeg 7.x), NOT bundled in this package.
  https://ffmpeg.org
- gptokeyb (gamepad-to-keyboard mapper, provided by PortMaster) — GPLv3
  https://github.com/PortsMaster/gptokeyb

No Star Wars / TIE Fighter game data is included in this port. The user
must provide their own legally owned TIE Fighter game data (1995
Collector's CD-ROM or 1998 Windows edition) in volkytfcoll353/gamedata.
