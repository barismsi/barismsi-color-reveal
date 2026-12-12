<img src="docs/color-reveal.svg" width="100%" alt="Color Reveal · Blender 5.1.2 · Add-on 4.12.2" />

**English** · [Türkçe](README.tr.md) &nbsp; / &nbsp; [Download add-on ZIP](https://github.com/barismsi/barismsi-color-reveal/raw/refs/heads/main/barismsi_color_reveal_addon.zip) &nbsp; · &nbsp; [View source](src/barismsi_color_reveal/__init__.py)

Keep a character in color as it walks through a grayscale set, or reveal color only inside a moving 3D volume. **Color Reveal** combines camera settings, object masks and controller cubes in Blender’s compositor.

## Comparison

| Original | Color Reveal |
| :---: | :---: |
| ![Three robots with teal, orange and purple shells](docs/original.jpg) | ![Only the central robot and its immediate surroundings retain their color](docs/volume.jpg) |

One cube surrounds the orange robot. The blue patch on the floor is inside the same volume. For a clean silhouette without the floor, select the robot and use **Secilenleri Renkli Tut**.

*Rendered with the packaged add-on in Blender 5.2.2 LTS using Cycles. This example tests a single color volume. The package targets Blender 5.1.2.*

## Installation

1. Save a copy of your scene and stop any active render.
2. [Download the add-on ZIP](https://github.com/barismsi/barismsi-color-reveal/raw/refs/heads/main/barismsi_color_reveal_addon.zip) and leave it compressed. The repository ZIP contains additional files.
3. In Blender, open **Edit → Preferences → Add-ons → Install from Disk** and select `barismsi_color_reveal_addon.zip`.
4. Enable **barismsi Color Reveal**. In the 3D Viewport, press **N** and open **Renk Efekti**. Check for **Surum 4.12.2**.

When upgrading, remove the previous add-on, restart Blender, install the new package and click **Cycles Renderini Yenile** once before rendering.

## Reproduce the shot

1. Set an active camera. Place a new mesh cube around the surfaces that should stay in color.
2. Select only the controller cube. In **Renk Efekti**, click **Secili Kupleri Renkli Alan Yap**. The controller hides automatically.
3. Use **Kupleri Goster** to move, rotate or scale the volume. Choose **Kupleri Gizle** to hide the controllers again.
4. Render a still. Move the camera and render again. The color boundary stays in the scene.

## Choose a mask

| Goal | Control | What changes |
| --- | --- | --- |
| Keep a region colorful | `Renkli Alan` | Surfaces inside the cube retain color. |
| Remove color locally | `Renksiz Alan` | The cube desaturates its region even in a color shot. |
| Follow a character | `Secilenleri Renkli Tut` | The object mask follows the selected subject and takes priority over the cubes. |
| Change the base look on a cut | `Normal` · `Renkli` · `Renksiz` | The active camera sets the base image. A grayscale camera still allows color volumes and selected objects. |

Animate the color amount from `0` to `1` for a gradual reveal. Version 4.12.2 supports up to **32 controllers** and **64 independently animated object groups**.

## Troubleshooting

- **The entire frame is gray.** Check whether visible surfaces are inside the cube and the color amount is above zero. A volume floating in front of an object will miss it.
- **The controller disappeared.** Use **Kupleri Goster**. The controller is hidden after setup.
- **Blender locks the interface during rendering.** Setup enables **Lock Interface**. Leave it enabled and update the setup between renders.

The [readable source](src/barismsi_color_reveal/__init__.py) matches the Python file in the [installation package](barismsi_color_reveal_addon.zip). The package also contains the original Turkish release notes.

[Report an issue](https://github.com/barismsi/barismsi-color-reveal/issues) &nbsp; · &nbsp; [More projects](https://github.com/barismsi)
