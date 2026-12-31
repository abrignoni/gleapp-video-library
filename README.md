# gleapp-video-library

These files are parts of [GLEAPP](https://github.com/abrignoni/GLEAPP). This is not a program, and there is nothing here to install.

GLEAPP reads videos with OpenCV, and OpenCV reads them with FFmpeg. The downloads of GLEAPP carry a build of FFmpeg without an HEVC decoder or encoder, because GLEAPP uses the decoder of the computer for HEVC. Every other decoder of the usual build is there. The IMM5 decoder is there for recordings with H.264 only: GLEAPP takes the HEVC out of the others itself and gives it to the computer's decoder.

Each release here has the built files, the FFmpeg source they were built from, the changes made to it, the settings of the build and the SHA-256 of every file. The scripts that build and check them are in the GLEAPP repository, and GLEAPP takes only the files whose SHA-256 it knows.

FFmpeg is free software and belongs to its authors: https://ffmpeg.org. The Windows and Linux files are under the LGPL version 2.1 or later, the macOS files, with the settings of conda-forge, under the LGPL version 3 or later. The texts are in each release. This is not a release of the FFmpeg project.

Questions and problems: https://github.com/abrignoni/GLEAPP/issues
