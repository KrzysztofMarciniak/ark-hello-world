# ark-hello-world

Short description of what ark-hello-world does.

## Requirements

- A c compiler with c99 support


## Build

```sh
./build.sh          # build
./build.sh debug    # build with -g -O0
./build.sh asan     # build with ASan/UBSan
./build.sh clean
```

## Formatting & linting

```sh
scripts/format.sh   # clang-format -i, or: ./build.sh format / cmake --build build --target format
scripts/lint.sh      # clang-tidy,     or: ./build.sh lint / cmake --build build --target lint
```

## Project layout

```
src/        source files
include/    public headers
examples/   example programs
tests/      unit tests
docs/       documentation
```

## License


