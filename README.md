# gleapp-video-library

These files are parts of [GLEAPP](https://github.com/abrignoni/GLEAPP). This is not a program, and there is nothing here to install.

GLEAPP reads videos with OpenCV, and OpenCV reads them with FFmpeg. The downloads of GLEAPP carry a build of FFmpeg without an HEVC decoder or encoder, because GLEAPP uses the decoder of the computer for HEVC. Every other decoder of the usual build is there. The IMM5 decoder is there for recordings with H.264 only: GLEAPP takes the HEVC out of the others itself and gives it to the computer's decoder.

Each release here has the built files, the FFmpeg source they were built from, the changes made to it, the settings of the build and the SHA-256 of every file. The scripts that build and check them are in the GLEAPP repository, and GLEAPP takes only the files whose SHA-256 it knows.

FFmpeg is free software under the LGPL version 2.1 or later. It belongs to its authors: https://ffmpeg.org. This is not a release of the FFmpeg project.

Questions and problems: https://github.com/abrignoni/GLEAPP/issues
