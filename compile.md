# how to compile this template

### supported platforms

- linux (gcc, clang)
- windows (msvc, clang)
- mac (gcc, clang)

> do note that mac is untested so far

### supported release target

- `debug` (debugging build, recommended)
- `release` (release build with debug info)
- `dist` (release build without debug info)

### cmake configure command

`cmake --preset=<os>-<compiler>-<release-target>`

> example: `cmake --preset=linux-gcc-debug`

### cmake build command

simply add the '--build' flag after the cmake command

> example: `cmake --build --preset=linux-gcc-debug`

IMPORTANT: the '--build' flag needs to be before the `--preset=` flag