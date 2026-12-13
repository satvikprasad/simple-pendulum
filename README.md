# simple-pendulum

A simulation of a simple pendulum, integrated numerically with Euler's method. Written in C with [Raylib](https://www.raylib.com/).

## Build

The scripts target macOS and expect Raylib in the `raylib` submodule.

```sh
git submodule update --init
./libs.sh    # builds Raylib
./build.sh
```

The program takes the pendulum's length, initial angle in degrees, and initial angular velocity in degrees per second.

```sh
./main 200 30 0
```
