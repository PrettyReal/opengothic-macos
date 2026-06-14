# Gothic 1 & Gothic 2 for macOS (OpenGothic)

Open-source reimplementation of Gothic 1 and Gothic 2: Night of the Raven for macOS.

Based on [OpenGothic](https://github.com/Try/OpenGothic) by Try.

## Requirements

- macOS 13+ (Intel or Apple Silicon)
- Gothic 1 and/or Gothic 2: Night of the Raven

## Installation

1. Download the `.app` bundle for your game
2. Place it in `/Applications` or anywhere you like
3. The games look for data in `~/Desktop/Gothic` or `~/Desktop/Gothic II`

## Manual game path

```bash
"Gothic II - OpenGothic.app/Contents/MacOS/gothic2" -g "/path/to/gothic2"
```

## Features

- Vulkan/Metal renderer with modern graphics
- Ray tracing support (optional)
- Mesh shaders (optional)
- SSAO, volumetric fog, screen-space reflections
- Native macOS app bundle

## Building from source

```bash
brew install glslang cmake
git clone --recurse-submodules https://github.com/Try/OpenGothic.git
cd OpenGothic
cmake -H. -Bbuild -DCMAKE_BUILD_TYPE:STRING=RelWithDebInfo
cmake --build ./build --target Gothic2Notr
```

## License

OpenGothic is licensed under MIT. Gothic is a trademark of Piranha Bytes.
