# Noggit 3 - SVGA3D Compatible Build

This branch contains patches to make Noggit 3 work on systems with limited OpenGL extension support, specifically targeting **Windows 11 ARM running in VMware** with SVGA3D virtual graphics.

## The Problem

When running Noggit 3 on Windows 11 ARM in VMware Fusion/Workstation, the application crashes with OpenGL extension errors:
- `GL_ARB_shader_draw_parameters` unsupported
- `GL_ARB_bindless_texture` unsupported

VMware's SVGA3D virtual GPU advertises OpenGL 4.3 support but lacks several modern extensions that Noggit originally required. These are performance optimization extensions that aren't technically essential for core functionality...If you don't mind 3 FPS...

## The Solution

### 1. Liquid Shader Fix (`src/glsl/liquid_vert.glsl`)

**Changed line 4** from:
```glsl
#extension GL_ARB_shader_draw_parameters : require
```
to:
```glsl
#extension GL_ARB_shader_draw_parameters : enable
```

**Added fallback** (lines 35-39):
```glsl
#ifdef GL_ARB_shader_draw_parameters
    draw_id = gl_DrawIDARB;
#else
    draw_id = 0; // Fallback for systems without GL_ARB_shader_draw_parameters
#endif
```

This makes `GL_ARB_shader_draw_parameters` optional instead of required. When unavailable, all liquid layers use index 0, which may cause visual issues with multiple liquid types on screen but prevents crashes.

### 2. Disabled Bindless Textures

Added CMake option: `-DNOGGIT_BINDLESS_TEXTURES=OFF`

This disables the `GL_ARB_bindless_texture` extension requirement, which is a performance optimization for texture handling.

## Building on Windows ARM

### Prerequisites
- Windows 11 ARM (physical or VM)
- Visual Studio 2022 with "Desktop development with C++" and ARM64 tools
- CMake 3.18+
- Qt 5.9.9 for Windows x64 (MSVC 2015 or 2017)
  - Download from: https://download.qt.io/new_archive/qt/5.9/5.9.9/

### Build Steps

1. **Clone this repository**
```batch
git clone https://github.com/suprsokr/noggit3.git -b SVGA3D
cd noggit3
```

2. **Configure CMake**
```batch
mkdir build-x86
cd build-x86
cmake .. -G "Visual Studio 17 2022" -A x64 ^
  -DCMAKE_PREFIX_PATH="C:/Qt/Qt5.9.9/5.9.9/msvc2015_64" ^
  -DCMAKE_INSTALL_PREFIX="C:/noggit3-build" ^
  -DNOGGIT_BINDLESS_TEXTURES=OFF
```

3. **Build**
```batch
cmake --build . --config Release --target noggit
```

4. **Deploy to existing Noggit installation**

Copy the built executable to your existing Noggit folder (which already has the Qt DLLs and data files):

```batch
copy bin\Release\noggit.exe <your-noggit-folder>\noggit-arm.exe
```

For example, if you have the pre-built Noggit in `C:\noggit`, run:
```batch
copy bin\Release\noggit.exe C:\noggit\noggit-arm.exe
```

5. **Run Noggit**
```batch
cd <your-noggit-folder>
noggit-arm.exe
```

## Performance Notes

- **Bindless textures disabled**: Slightly higher CPU overhead for texture management
- **Shader draw parameters fallback**: May cause visual artifacts with multiple liquid types

For optimal performance, use native hardware or a system with full OpenGL 4.6+ extension support.

## Testing Environment

Successfully tested on:
- Windows 11 ARM (Build 26200)
- VMware Fusion/Workstation with SVGA3D
- OpenGL 4.3 (Core Profile) Mesa 24.1.0
- Vendor: VMware, Inc.

## Upstream

Fork: https://github.com/suprsokr/noggit3  
Based on: https://github.com/wowdev/noggit3

These patches are specific to systems with limited OpenGL extension support and are not intended for upstream merge without conditional compilation guards.

## License

GPL-3.0 (same as upstream Noggit3)
