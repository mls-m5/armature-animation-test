# armature-animation-test

A small test of a 2D armature (a skeleton of bones) drawn with SDL2: a
stick figure whose left leg swings, drawn as white lines on a red
background.

## Building

The submodules (`lib/sdlpp`, `lib/matmath`) are needed:

    git submodule update --init

Native (needs SDL2 and a C++20 compiler):

    cmake -S . -B build
    cmake --build build
    ./build/armature-animation-test

Web (Emscripten):

    emcmake cmake -S . -B build-web
    cmake --build build-web

This gives `build-web/armature-animation-test.html` (with its `.js` and
`.wasm`), to be served over http. `-DWEB_SHELL_FILE=<file>` uses another
HTML shell. The old `Matmakefile` is still there but CMake is the way to
build now.

## Status

- Works natively: the window opens and the figure animates for 1000 frames
  (a few seconds), then the program quits, as it always did. It reads no
  input, not even closing the window.
- The web build runs the same frames forever instead (the browser's main
  loop); not yet tested in a browser.
- An early test: the movement is a placeholder (see the last commit).
