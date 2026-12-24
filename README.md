![ChillCAD — 3D modeling](Assets/banner-500x80.png)

# ChillCAD: Relaxing 3D Modeling

ChillCAD is a simple, fast 3D modeling app for Windows, Android, iPhone, and iPad.

Design practical parts, experiment with shapes, and prepare models for 3D printing. Start with parametric objects, adjust their dimensions, and combine them using Boolean operations.

Work offline, without an account, using mouse, keyboard, or touch controls.

## Download

Get ChillCAD from the official store for your device:

| Platform | Download |
| --- | --- |
| iPhone & iPad | [Download on the App Store](https://apps.apple.com/app/id6850168061) |
| Android | [Get it on Google Play](https://play.google.com/store/apps/details?id=com.hippogames.chillcad) |
| Windows | [Get it from Microsoft Store](https://apps.microsoft.com/detail/9PJD93QRZLB0) |

## Documentation

Visit the [ChillCAD Wiki](https://github.com/hippogamesunity/ChillCAD/wiki) for documentation and [controls and keyboard shortcuts](https://github.com/hippogamesunity/ChillCAD/wiki/Controls-and-keyboard-shortcuts).

## Key features

- **Parametric shapes and parts.** Create basic solids, gears, internal and external threads, springs, tires, propellers, grids, text, and more. Adjust each shape through its own parameters.
- **Boolean modeling.** Combine solids, subtract holes, and intersect volumes using masks. Combined objects preserve their source shapes, allowing you to separate them for further editing.
- **Sketch and extrude.** Draw a closed 2D outline, edit its vertices and coordinates, and give it thickness to create a custom part.
- **Precise transforms.** Set dimensions, position, rotation, and scale numerically. Use grid snapping, mirror objects, and place parts on the workplane.
- **Smart duplication.** Repeat movement, rotation, and scaling to create patterns of objects.
- **Experimental deformations.** Preview and apply twists or vary the scale between an object's base and top. The original geometry is preserved for resetting the deformation.
- **Organized projects.** Work with multiple tabs, arrange projects in folders, and manage objects through a hierarchy with grouping, visibility, and locking.
- **Autosave and undo/redo.** Keep your work saved and revisit earlier modeling steps.
- **Offline workflow.** Modeling, local saving, and file export work without an account or an internet connection.

## Import and export

Import **STL, FBX, and 3MF** models into your project, or turn **SVG** artwork into extruded geometry.

Export an entire project or selected parts as **STL, 3MF, or FBX**. For 3D printing, load the exported STL or 3MF into your preferred slicer.

Save editable projects in ChillCAD's native **JSON** format to retain their structure and parameters.

# AI agents and MCP

ChillCAD includes a local MCP server for inspecting and editing models,
controlling the interface, capturing screenshots, and saving projects.

## Connect

1. Open **Settings → Additional settings → Connect AI agent (MCP)**.
2. Enable **MCP server**.
3. Connect using **Streamable HTTP** and the URL shown in ChillCAD.

Default URL: `http://127.0.0.1:8231/mcp`

No token or Authorization header is required. If the default port is busy,
use the actual URL displayed in the main menu.

The MCP client must run on the same computer as ChillCAD.

## Instructions for agents

First call `csg_get_state` and read `csg://guide`.
Inspect `csg_list_shapes` and `csg_get_shape` before modeling.

Preserve the current project. Poll `csg_job` until long operations finish,
verify results with `csg_screenshot`, and save using
`csg_project` with `action=save`.

Coordinates are XYZ with Z up. Lengths are in millimeters.

Use `csg_ui` to inspect and operate the interface.
Use `csg_screenshot` with `view=interface` to capture the complete UI.

## Local access

While enabled, local programs can read and modify projects through MCP.
The server listens only on loopback and validates Host and browser Origin.
Disable the server in settings to stop access.

Created by **Hippo Games**.
