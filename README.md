# Noggit3 - macOS ARM64 (Apple Silicon) Build

This branch contains patches to build and run Noggit3 natively on macOS ARM64 (M1/M2/M3 Macs).

**GitHub Repository**: https://github.com/suprsokr/noggit3  
**Branch**: `osx-arm64`

## The Problem

macOS OpenGL is limited to version 4.1 and has several critical restrictions that prevent the upstream Noggit3 from running:

1. **Missing Extensions**: `GL_ARB_bindless_texture` and `GL_ARB_shader_draw_parameters` are not supported
2. **Sampler Limit**: Fragment shaders are limited to 16 texture samplers (Noggit originally required 32)
3. **Deprecated Status**: OpenGL is deprecated on macOS in favor of Metal (but still functional)

Without these patches, Noggit crashes on launch with shader compilation errors.

## What Was Changed

### 1. Bindless Texture Extension (Fragment Shaders)

Changed all fragment shaders from requiring to optionally enabling `GL_ARB_bindless_texture`:

**Modified files:**
- `src/glsl/m2_frag.glsl`
- `src/glsl/m2_depth_frag.glsl`
- `src/glsl/wmo_frag.glsl`
- `src/glsl/wmo_depth_frag.glsl`
- `src/glsl/ribbon_frag.glsl`
- `src/glsl/particle_frag.glsl`

**Change:**
```glsl
#extension GL_ARB_bindless_texture : require
```
to:
```glsl
#extension GL_ARB_bindless_texture : enable
```

All shaders already had `#ifdef use_bindless` fallback code, so changing from `:require` to `:enable` allows them to compile and use the fallback path.

### 2. Shader Draw Parameters Extension (Vertex Shader)

Modified `src/glsl/liquid_vert.glsl` to gracefully handle missing `GL_ARB_shader_draw_parameters`:

**Change 1 - Line 4:**
```glsl
#extension GL_ARB_shader_draw_parameters : require
```
to:
```glsl
#extension GL_ARB_shader_draw_parameters : enable
```

**Change 2 - Added fallback in main():**
```glsl
else
{
  gl_Position = projection * model_view * position;
#ifdef GL_ARB_shader_draw_parameters
  draw_id = gl_DrawIDARB;
#else
  draw_id = 0; // Fallback for systems without GL_ARB_shader_draw_parameters
#endif
}
```

### 3. Terrain Sampler Limit

Reduced terrain texture array size in `src/glsl/terrain_frag.glsl` to fit within macOS's 16-sampler limit:

**Change 1 - Line ~31:**
```glsl
uniform sampler2DArray texture_arrays[31];
```
to:
```glsl
// Reduced from 31 to 15 for macOS OpenGL 4.1 sampler limit (max 16 total)
uniform sampler2DArray texture_arrays[15];
```

**Change 2 - `texture_color()` function:**

Removed cases for indices 15-30 and added fallback:
```glsl
  else if(array_index == 14)
  {
    return texture(texture_arrays[14], vec3(vary_texcoord + anim_uv, index_in_array)).rgb;
  }
  else
  {
    // Fallback for macOS OpenGL 4.1 sampler limit (max 16 total, 15 + alphamap)
    return vec3(0.0, 0.0, 0.0);
  }
}
```

### 4. CMake Configuration

Disabled bindless textures in the build by setting:
```
-DNOGGIT_BINDLESS_TEXTURES=OFF
```

This prevents the C++ code from defining the `USE_BINDLESS_TEXTURES` macro.

## Build Instructions

### 1. Install Dependencies

```bash
# Install Homebrew if not already installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required dependencies
brew install cmake qt@5 luajit

# Ensure Xcode Command Line Tools are installed
xcode-select --install
```

### 2. Clone Repository

```bash
# Clone to a LOCAL directory (NOT a network share!)
cd ~/
git clone https://github.com/suprsokr/noggit3.git
cd noggit3
git checkout osx-arm64
```

**⚠️ Important**: Do not build on a network share (e.g., `/Volumes/...`). The build will fail with "Operation not permitted" errors. Always build in a local directory like `~/noggit3`.

### 3. Configure with CMake

```bash
mkdir build-macos
cd build-macos

cmake .. \
  -DCMAKE_PREFIX_PATH="$(brew --prefix qt@5)" \
  -DCMAKE_BUILD_TYPE=Release \
  -DNOGGIT_BINDLESS_TEXTURES=OFF \
  -DNOGGIT_WITH_SCRIPTING=ON \
  -DLUA_LIBRARIES="$(brew --prefix luajit)/lib/libluajit-5.1.dylib" \
  -DLUA_INCLUDE_DIR="$(brew --prefix luajit)/include/luajit-2.1"
```

**Key CMake Options:**
- `NOGGIT_BINDLESS_TEXTURES=OFF` - **Required** for macOS compatibility
- `NOGGIT_WITH_SCRIPTING=ON` - Enables Lua scripting support (optional)

### 4. Build

```bash
cmake --build . -j$(sysctl -n hw.ncpu)
```

Build time is typically 2-5 minutes on Apple Silicon.

### 5. Run Noggit

```bash
cd bin
./noggit.app/Contents/MacOS/noggit
```

## Known Limitations

### 1. Reduced Terrain Texture Layers

Terrain chunks are limited to **15 texture layers** instead of the original 31. 

**Impact**: Chunks using more than 15 texture layers will render with black/missing textures for layers 16+. This is unlikely to affect most WoW 3.3.5a maps, as vanilla content rarely uses more than 4-8 layers per chunk.

### 2. No Bindless Texture Support

Performance may be slightly lower compared to systems with bindless texture support due to increased CPU overhead in texture binding.

**Impact**: Minimal for most editing tasks. You may notice slightly lower framerates when viewing areas with many different textures.

### 3. OpenGL Deprecated on macOS

Apple has deprecated OpenGL in favor of Metal. Future macOS versions may remove OpenGL support entirely.

**Impact**: This build works on current macOS versions (tested on macOS 13+) but may break in future macOS releases. A Metal-based renderer would be required for long-term macOS support.

## Troubleshooting

### Build Fails: "Operation not permitted"

**Problem**: CMake fails with permission errors when writing files.

**Solution**: You're building on a network share. Move the source code to a local directory:
```bash
cp -r /Volumes/dev/noggit3 ~/noggit3
cd ~/noggit3
# Continue with build steps
```

### Shader Compilation Errors on Launch

**Problem**: Noggit crashes with errors about unsupported OpenGL extensions.

**Solution**: 
1. Verify you're on the correct branch with all shader patches
2. Ensure CMake was configured with `-DNOGGIT_BINDLESS_TEXTURES=OFF`
3. Rebuild from scratch: `rm -rf build-macos && mkdir build-macos`

### Black Screen When Loading Map

**Problem**: Noggit launches but shows a black screen when opening a map.

**Solution**: Run from terminal to see error messages:
```bash
cd ~/noggit3/build-macos/bin
./noggit.app/Contents/MacOS/noggit
```

Look for shader compilation errors in the output.

### Qt Errors: "Cannot find Qt5"

**Problem**: CMake can't find Qt5.

**Solution**: Ensure Qt@5 is installed and properly linked:
```bash
brew install qt@5
brew link qt@5
```

Then use the full path in CMake:
```bash
cmake .. -DCMAKE_PREFIX_PATH="$(brew --prefix qt@5)"
```

## Upstream

This is a fork/branch of the official Noggit3 repository:

**Official Repository**: https://github.com/wowdev/noggit3

These patches are specific to macOS ARM64 compatibility and may not be suitable for upstream merge due to the reduced feature set (fewer texture layers, no bindless textures).

## License

This software is open source software licensed under GPL3, as found in the COPYING file.

## Discord

You can follow Noggit's development and get the latest builds here: https://discord.com/invite/UbdFHyM
