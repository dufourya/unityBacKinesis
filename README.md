# BacKinesis

BacKinesis is a Unity 2D simulation of bacterial chemotaxis. Randomly colored
capsule-shaped organisms move through an environment containing animated,
color-changing attractors ("pucks"). Each organism evaluates its relative
position and color affinity to the pucks and alternates between swimming and
random tumbling, producing emergent chemotactic motion.

The project is named for the product entry in `ProjectSettings/ProjectSettings.asset`
and was created by Yann Dufour.

![Project icon](Assets/Sprites/icon.png)

## Included demo

The repository contains a prebuilt WebGL export in `connectwebgl.zip`. Extract
the archive and serve its contents through a local web server; opening
`index.html` directly may be blocked by browser security rules.

```bash
unzip connectwebgl.zip -d Build/WebGL
cd Build/WebGL
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

The archive was built with Unity `2020.3.11f1`. Its build metadata is also
available inside the archive as `GUID.txt`, `ProjectVersion.txt`, and
`dependencies.txt`.

## Unity requirements

- Unity `2020.3.11f1` (revision `99c7afb366b3`)
- Universal Render Pipeline `10.5.0`
- A modern browser for the included WebGL build

The resolved package versions are recorded in
[`Packages/packages-lock.json`](Packages/packages-lock.json). The direct package
dependencies are listed in [`Packages/manifest.json`](Packages/manifest.json).

## Open and run

1. Install Unity 2020.3.11f1 with the 2D and WebGL modules.
2. Open the repository root as a Unity project.
3. Open [`Assets/Scenes/Main.unity`](Assets/Scenes/Main.unity).
4. Press **Play** in the Unity Editor.

The scene is the only enabled scene in
[`ProjectSettings/EditorBuildSettings.asset`](ProjectSettings/EditorBuildSettings.asset).
It contains a black orthographic camera, URP lighting and volume components,
groups of capsule and puck instances, and four boundary walls.

## Controls

- Press **Play** to start the simulation.
- Drag a puck with the mouse to move it around the scene.
- Moving the cursor onto a puck changes the active cursor to the texture assigned
  to `cursorTexture` on the `Puck` component.
- Dragging a puck also advances its hue incrementally.

## Simulation behavior

### Capsules

The [`Capsule`](Assets/Scripts/Capsule.cs) component:

- Gives each capsule a random hue and matching trail color.
- Finds every `Puck` in the scene and stores its position and hue affinity.
- Applies random torque and forward thrust to move and tumble.
- Measures a weighted sum of distances to pucks and uses changes in that sum to
  decide whether the next update is a swimming or tumbling step.
- Reverses its rotation when it collides with objects tagged `Wall`.

### Pucks

The [`Puck`](Assets/Scripts/Puck.cs) component:

- Starts with a random hue that continuously rotates through the HSV spectrum.
- Applies thrust, torque, drag, angular drag, and an inward force that keeps
  the attractors near the scene center.
- Updates both the sprite color and a translucent particle-system color.
- Supports mouse dragging and direct hue adjustment.

### Prefabs and scene assets

- [`Capsule.prefab`](Assets/Prefabs/Capsule.prefab) combines the capsule sprite,
  physics body, movement script, trail renderer, and URP shadow renderer.
- [`Puck.prefab`](Assets/Prefabs/Puck.prefab) combines the puck sprite, 2D
  physics, puck script, particle system, and 2D point light.
- [`wall.prefab`](Assets/Prefabs/wall.prefab) provides the tagged collision
  boundaries.
- [`Puck.controller`](Assets/Prefabs/Puck.controller) and
  [`PuckAnimation.anim`](Assets/Prefabs/PuckAnimation.anim) contain the puck
  animation state and animation clip.
- [`Wall_material.physicsMaterial2D`](Assets/Wall_material.physicsMaterial2D)
  configures the wall collision material.
- The assets under [`Assets/Sprites/`](Assets/Sprites/) contain the capsule,
  puck, square, doughnut, move-me cursor, and project icon textures.

## Rendering and project configuration

The project uses the Universal Render Pipeline:

- [`Assets/UniversalRenderPipelineAsset.asset`](Assets/UniversalRenderPipelineAsset.asset)
- [`Assets/New 2D Renderer Data.asset`](Assets/New 2D Renderer Data.asset)
- [`Assets/Scenes/Main/Global Volume Profile.asset`](Assets/Scenes/Main/Global%20Volume%20Profile.asset)
- [`Assets/Scenes/Main_Profiles/Main Camera Profile.asset`](Assets/Scenes/Main_Profiles/Main%20Camera%20Profile.asset)

The main scene uses a 1920x1080 desktop resolution with a 1280x720 WebGL
template. The WebGL template is set to the minimal Unity application template.

The repository also includes a GitHub for Unity plugin under
[`Assets/Plugins/GitHub/Editor/`](Assets/Plugins/GitHub/Editor/). It is editor
integration data and DLL content; it is not required by the simulation runtime.

## Repository layout

```text
Assets/
  Prefabs/       Capsule, puck, wall, and puck animation assets
  Scenes/        Main scene and URP profiles
  Scripts/       2D runtime behavior for capsules and pucks
  Sprites/       Source textures and cursor imagery
  Plugins/       Bundled GitHub for Unity editor plugin
Packages/        Direct and resolved Unity package manifests
ProjectSettings/ Unity project, physics, graphics, build, and package settings
UserSettings/    Local Unity Editor preference state
connectwebgl.zip Prepared WebGL build
webgl_sharing    Unity Connect sharing identifier
LICENSE          GNU General Public License v3
```

## Build

In the Unity Editor:

1. Open **File > Build Settings**.
2. Select **WebGL** and click **Switch Platform**.
3. Confirm that `Assets/Scenes/Main.unity` is enabled.
4. Click **Build** or **Build and Run**.

For a desktop build, select the appropriate Unity build target instead. The
scene, URP assets, and package dependencies are already configured in the
repository.

## License

This repository is licensed under the
**GNU General Public License v3.0**. See [`LICENSE`](LICENSE) for the full text.
