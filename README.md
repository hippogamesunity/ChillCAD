# ChillCAD: Relaxing 3D Modeling

ChillCAD is a simple, fast 3D modeling app for your phone or tablet.

Design practical parts, experiment with shapes, and prepare models for 3D printing. Start with parametric objects, adjust their dimensions, combine them, and refine your design with controls made for touchscreens.

[Get it on Google Play](https://play.google.com/store/apps/details?id=com.hippogames.chillcad)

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

## AI agents and MCP

ChillCAD includes a local **Model Context Protocol (MCP)** server that lets compatible AI agents work directly with the running editor.

Describe the part you need, then let an agent create objects, adjust dimensions, organize the scene, perform boolean operations, inspect the result, and export the model. You can continue editing the same project manually.

Agents can:

- Inspect the project, object hierarchy, dimensions, and editable shape parameters.
- Create and modify batches of parametric objects.
- Move, rotate, scale, mirror, duplicate, group, and combine parts.
- Control the camera and capture viewport images to check their work.
- Open, save, and export projects.
- Use the editor's undo/redo history. Modeling operations respect locked objects.

### Connecting an agent

MCP requires a **desktop build or the Unity Editor**. It is not included in Android, iOS, or WebGL builds.

1. Open **Settings → Additional settings → Connect AI agent (MCP)**.
2. Copy the connection prompt shown in the window.
3. Configure a compatible MCP client on the same computer using **Streamable HTTP**, the displayed server address, and the supplied Bearer token.
4. Give the agent a modeling task.

The default address is `http://127.0.0.1:8231/mcp`. If that port is occupied, ChillCAD selects another available port; always use the address shown in the connection window.

The server provides a modeling guide through `csg://guide`, tools for discovering shapes and their parameters, background job tracking, and viewport screenshots for checking results.

Example task:

> Create a 60 × 40 × 3 mm mounting plate with four 4 mm through-holes, each centered 6 mm from the adjacent edges. Save it as “Mounting plate” and export an STL.

---

Created by **Hippo Games**.
