Compilation steps:

1. install android NDK r10e from http://dl.google.com/android/repository/android-ndk-r10e-linux-x86_64.zip
1. extract NDK and set and export environment variable ANDROID_NDK to point to the extracted NDK directory
1. install required build tools (for ubuntu: sudo apt-get install build-essential)
1. install required jpeg dev lib: sudo apt-get install libopenjpeg-dev
1. clone this repo
1. cd to cloned repo
1. git submodule update --init --recursive
1. git checkout release/3.0
1. git remote add skye https://github.com/skyebook/FFmpeg.git
1. git fetch skye
1. git cherry-pick adbbf0b8cae1351c984aca6968c39fbb10ea5830
1. execute ./android_build.sh
1. copy ffmpeg executable from build/armeabi-v7a/bin/ffmpeg

