# GD 3D

GD 3D is a Geode mod that gives Geometry Dash levels a 3D
presentation while the game handles movement, collisions, music, sound effects,
checkpoints, and level progress. It works in Classic and Platformer levels.

## Requirements

- Geometry Dash 2.2091
- Geode 6.0.0
- 64-bit Android (ARM64), Android 8.0 or later

Install the `.geode` package in Geode. Select **3D** in the mod settings or in
the pause menu. **Original** uses the game's regular view.

## Cameras and colors

- Classic pause menu cycles Side, Three-Quarter and First Person. Auto remains
  available in Geode settings.
- Platformer pause menu toggles Orbit and First Person independently of Classic.
- Object tint is read from the live sprite quad with a displayed-color fallback.
- The 3D models use the captured object tint as their base color.
- This source revision requires an Android ARM64 build before installation.

## Features

- Three.js rendering with 3D player forms, platforms, hazards, portals and coins.
  Vehicles use the player's colors. The ship, UFO and wave-style jet include a
  visible cube pilot.
- Live level colors, layered backgrounds and decorations, and 3D ground and
  ceiling surfaces that follow gameplay limits.
- Flat sprites for supported original decorations, with rotation and skew.
  Gameplay text objects use live label content, position, scale, color and
  opacity. Text uses a system font in the 3D view.
- The finish-portal gradient behind the final stretch of Classic levels, plus a
  Level Complete message in the 3D HUD.
- Camera support for scripted targets and edges, zoom, rotation, offset, and
  shake. In Platformer, drag outside the movement buttons to orbit the camera.
  The pause menu and completion results appear over a still of the 3D scene.
- Low, Medium, Classic, High, and Ultra quality profiles. The Classic profile
  is a side-on 3D view. **Show 3D FPS** controls the rendering counter.
- Live particles with position, orientation, size, color and opacity. A soft
  glow substitutes for particle textures when they are unavailable.
- Optional Globed support for up to 20 nearby visible remote avatars, including
  dual icons, colors and forms. Use Original graphics to access Globed's
  gameplay overlays. Globed manages the network connection and gameplay rules.
- The **Only 3D Supported** toggle in the level Share dialog adds a description
  marker that opens the level in 3D for GD 3D users. Other clients can still
  open the level normally.
- Rendering starts after Three.js draws its first frame. If setup fails at
  launch, choose Retry 3D or Original. Texture readback is asynchronous on
  OpenGL ES 3 and rate-limited on OpenGL ES 2.

The 3D renderer is for gameplay. The level editor uses Geometry Dash's regular
view.

## Credits

Project concept and testing by EituProGamer. This implementation was developed
with ChatGPT assistance. Three.js and the Globed soft-link API are MIT licensed.
Their license texts are included with the mod.

## Build

The Android ARM64 package was built using Geode SDK 6.0.0, Geode CLI 4.0.2,
Android NDK r29 and Geode bindings commit
`e4124b0094bfafd3ce6948ef360854ec47173a41`. Install the SDK's
`Geode.android64.so` release binary in the SDK's `bin/6.0.0/` directory.
The Geode CLI must be on PATH.

```sh
export GEODE_SDK=/path/to/geode
export GEODE_BINDINGS_REPO_PATH=/path/to/bindings
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release -DGEODE_TARGET_PLATFORM=Android64 \
  -DCMAKE_TOOLCHAIN_FILE=/path/to/ndk/build/cmake/android.toolchain.cmake \
  -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-26
cmake --build build
```

The build produces `build/eituprogamer.gd3d.geode`. The source archive includes
the generated Java bridge. After changing the Java source, regenerate it with
JDK 17, Android API 35's `android.jar`, and R8 8.9.35:

```sh
ANDROID_JAR=/path/to/android.jar R8_JAR=/path/to/r8.jar ./android/build-dex.sh
```
