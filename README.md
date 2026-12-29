# 3A_Content Library

**User Manual for LightWave Layout**

**3A_Content Library** lets you save, organize, and reuse objects, materials, and scenes through a local asset library. Its interface combines a folder hierarchy, name-based search, thumbnails, favorites, and tools for placing content directly in the viewport.

Command names in this manual match the English labels displayed in the plugin interface.

## Contents

- [1. Installation and Getting Started](#1-installation-and-getting-started)
- [2. Interface Overview](#2-interface-overview)
- [3. Paths and File Formats](#3-paths-and-file-formats)
- [4. Folder Hierarchy](#4-folder-hierarchy)
- [5. Search](#5-search)
- [6. Filters, Sorting, and Favorites](#6-filters-sorting-and-favorites)
- [7. Thumbnails and Asset Selection](#7-thumbnails-and-asset-selection)
- [8. Saving Content to the Library](#8-saving-content-to-the-library)
- [9. Placing Objects in the Scene](#9-placing-objects-in-the-scene)
- [10. Replacing Objects](#10-replacing-objects)
- [11. Applying and Restoring Materials](#11-applying-and-restoring-materials)
- [12. Opening and Adding Scenes](#12-opening-and-adding-scenes)
- [13. Managing Assets and Folders](#13-managing-assets-and-folders)
- [14. Integration with 3A_Scene List](#14-integration-with-3a_scene-list)
- [15. Cache and Performance](#15-cache-and-performance)
- [16. Keyboard and Mouse Reference](#16-keyboard-and-mouse-reference)
- [17. Workflow Examples](#17-workflow-examples)
- [18. Troubleshooting](#18-troubleshooting)
- [19. Backups and Moving Projects](#19-backups-and-moving-projects)

## 1. Installation and Getting Started

### Installation

The plugin is intended for **LightWave Layout on 64-bit Windows**. The compiled package contains `3A_ContentLibrary.p` inside the `3A_Content Library` folder.

1. Extract the ZIP file to a permanent folder on your computer.
2. In Layout, use the plugin management tools to add `3A_ContentLibrary.p`.
3. Find the **3A_ContentLibrary** command and assign it to a menu or keyboard shortcut through Layout's configuration tools.
4. Run the command to open the library window.

When replacing an older installation, add the updated `.p` file through plugin management again so that the included instance handler is registered, then restart Layout.

The `.p` file is the plugin you install. The source code package is supplied separately and is not required for normal use.

### First Use

1. Click **Browse...** next to **Library** and select your library folder.
2. Create or select a subfolder in the hierarchy.
3. Select an object in Layout and click **Save Object**.
4. Select the new asset and use **Set Thumbnail...** to assign an image.
5. Drag the thumbnail into a 3D viewport in Layout.

If no previously saved library location is available, the plugin attempts to use a folder named `3A_Content Library` in the user's Documents folder.

### Initial Settings

| Option | Initial Setting |
| --- | --- |
| Content type | **Show all** |
| Thumbnail size | **Medium** |
| Drag representation | **Shaded Solid** |
| Geometry snapping | **Snap to mesh** enabled |

## 2. Interface Overview

<img width="1485" height="902" alt="Captura de ecrã 2026-12-26 195934" src="https://github.com/user-attachments/assets/5bc2ca34-1a5d-45a5-b546-5f37f71cb8cb" />

| Area or Command | Purpose |
| --- | --- |
| **Library** | Displays the root folder of the local library. |
| **Browse...** | Selects a different library root. |
| **Refresh** | Updates the folder hierarchy and displayed content. |
| **Show all / Objects / Materials / Scenes** | Chooses which content types to display. |
| **Scene LWO** | Displays the project root for extracted object, material, and scene files. |
| **Choose...** | Selects the project root; the required content subfolders are created automatically. |
| **Save Object** | Saves the objects selected in Layout as library assets. |
| **Save Material** | Saves the surface selected in the Surface Editor. |
| **Save Scene** | Saves a copy of the scene as an asset. |
| **Set Thumbnail...** | Assigns a thumbnail image to the active asset. |
| **Manage...** | Provides asset and folder management commands. |
| **Sort** | Sets the asset display order. |
| **Favorites** | Displays favorites from the entire library while respecting the content type filter. |
| **Bounding Box / Wireframe / Shaded Solid** | Sets the object representation used during dragging. |
| **Small / Medium / Large** | Sets the thumbnail size. |
| **Search** | Finds folders and assets by name. |
| Folder hierarchy | Provides folder navigation and organization. |
| Asset grid | Displays thumbnails, names, selection indicators, and favorites. |
| **Snap to mesh** | Places objects on geometry found beneath the cursor. |
| **Grid snap** | Snaps placement to the grid when using the view's reference plane. |
| **Restore last material** | Restores the surface state saved before the last material application recorded by the plugin. |
| Status bar | Displays operation results, instructions, and error messages. |

The window can be resized. Drag the divider to the right of the folder hierarchy to adjust the sidebar width. The arrow button next to the search field hides or reveals the sidebar.

## 3. Paths and File Formats

### Library: Asset Storage Location

**Library** is the folder containing your assets and their folder structure. Changing it selects a different library; it does not automatically move content from the previous location.

Use **Browse...** to select the folder. The path field displays the location and is not a free-text editor. The **X** button inside the field resets the library location to the default folder in Documents. It does not delete files from the previous library.

### Scene LWO: Project Content Destination

Although the interface label is **Scene LWO**, this field sets the project root for native **object, material, and scene files** extracted from library assets. It is independent of **Library**.

For example, with `E:\CONTENT\Backup` selected, the plugin creates or reuses:

| Content | Destination |
| --- | --- |
| Objects | `E:\CONTENT\Backup\Objects` |
| Scenes | `E:\CONTENT\Backup\Scene` |
| Materials | `E:\CONTENT\Backup\Materials` |

1. Click **Choose...**.
2. Select an existing project root, rather than its `Objects` subfolder.
3. The plugin creates the `Objects`, `Scene`, and `Materials` subfolders if needed. Existing folders and their files are preserved.
4. Add content through drag and drop, double-click, object replacement, or scene opening/importing. Each extracted native file uses its corresponding destination.

Changing this path changes the destination for subsequent operations, including assets that have already been used in another project. Previously extracted files are left in place so existing scenes do not lose their references. Files already in use are not automatically moved or relinked.

The **X** button restores **Alongside the library asset** behavior: native files are extracted next to their library assets when no project root is selected.

This field does not set the destination for **Save Object**, **Save Material**, or **Save Scene**. Those commands save library assets to the active folder under the upper **Library** path. Changing **Library** selects a different asset library without changing the project destination.

Scene and material extraction does not automatically collect external dependencies. Referenced objects, textures, and renderer resources must still be available. The recorded Content Directory used by **Open Scene** remains separate from the extraction destination.

### File Formats

| Extension | Contents |
| --- | --- |
| `.3aobj` | Object asset containing LightWave object data and an optional thumbnail. |
| `.3amat` | Material asset containing surface data and an optional thumbnail. |
| `.3ascene` | Scene asset containing scene data and, when available, the Content Directory and a thumbnail. |
| `.lwo` | Native object file extracted for use in Layout. |
| `.lws` | Native scene file extracted for opening or importing. |
| `.slib` / `.srf` | Native surface data used when applying materials. |

The asset grid recognizes the library's asset formats. Copying a `.lwo`, `.lws`, or image file into a library folder does not automatically convert it into an asset. Use the appropriate **Save** command.

Extracted objects, scenes, and materials retain the asset name shown in the library, with the appropriate native extension (`.lwo`, `.lws`, `.slib`, or `.srf`). For example, `Living Room.3ascene` becomes `Living Room.lws`, and `Metal Material.3amat` becomes `Metal Material.slib` for a surface-library material. If a different file with the same name already exists, the plugin adds a short suffix such as `-01` or `-02`. An identical file that has already been extracted may be reused. Existing files referenced by older scenes are not renamed or deleted. Material application preserves the target surface identity; the filename rule does not rename polygon surface assignments.

## 4. Folder Hierarchy

### Selecting and Expanding Folders

- Click a folder's **name** to select it and display its contents.
- Click the **arrow to its left** to expand or collapse its children.
- Hold **Ctrl** and click the **arrow** to expand the folder and all its descendants. If the branch is already fully expanded, the same action collapses it.
- If a partially expanded branch contains collapsed descendants, **Ctrl + click on the arrow** expands the entire branch.

Recursive expansion and collapse are limited to the selected branch. Clicking a folder name does not, by itself, expand that folder's hierarchy.

When the hierarchy has keyboard focus, the **Right Arrow** and **Left Arrow** keys expand and collapse the active folder.

### Parent Folder Contents

Selecting a folder also displays assets stored in its subfolders. For example, selecting **Objects** lets you browse the objects in that category without opening each folder individually.

The content type filter still applies. When **Favorites** is enabled, the grid instead displays favorites from the entire library.

### Selecting Multiple Folders


| Action on Folder Names | Result |
| --- | --- |
| Click | Selects one folder. |
| **Ctrl + click** | Adds a folder to the selection or removes it from the selection. |
| **Shift + click** | Selects a range of folders in the hierarchy's visible order. |

<img width="703" height="493" alt="4  Multi Folder 2" src="https://github.com/user-attachments/assets/6e10ac73-8762-47ae-b7fb-7e8db6842447" />

Do not confuse **Ctrl + click on a name**, which changes the selection, with **Ctrl + click on an arrow**, which expands or collapses a branch.



Multiple folder selection allows you to browse content from several folders and move folders together. Folder naming and deletion commands operate on the active folder; they do not recursively delete every selected folder.

<img width="703" height="493" alt="4  Folder Hierarchy 2" src="https://github.com/user-attachments/assets/286004a3-196b-44c7-aec9-2d3c213233b4" />

### Scrolling and Sidebar Width

Use the mouse wheel and the horizontal and vertical scrollbars to navigate. The hierarchy scrollbars use a visual style matching the asset area.

To make the hierarchy wider, drag the divider on its right. The divider resizes the sidebar; the horizontal scrollbar moves its contents sideways.

## 5. Search

The **Search** field finds folders and assets throughout the library root, including items inside collapsed folders.

1. Enter a full name, prefix, suffix, or another part of a name.
2. The plugin searches without distinguishing between uppercase and lowercase letters.
3. When it finds a folder, it reveals the required path and selects the folder.
4. When it finds an asset, it opens the containing folder and selects the thumbnail.

<img width="703" height="493" alt="5  Search 2" src="https://github.com/user-attachments/assets/467ef649-c64f-42a8-a1e5-66a24fef11ce" />

Exact matches take priority, followed by names beginning with the search text, and then names containing it elsewhere. If several matches exist, the status bar displays their count; navigation moves to the best match found. Search does not display a separate grid containing every matching result.

To make a result visible, search may switch the content filter to **Show all** and turn off **Favorites**. The **X** button clears the search text but does not automatically return to the previously selected folder.

The first search in a large library may need to wait for the name index to finish building.

## 6. Filters, Sorting, and Favorites

### Content Type


| Option | Displayed Content |
| --- | --- |
| **Show all** | Objects, materials, and scenes. |
| **Objects** | Object assets. |
| **Materials** | Material assets. |
| **Scenes** | Scene assets. |

<img width="703" height="493" alt="6  Filters, Sorting 2" src="https://github.com/user-attachments/assets/9263a0c5-5e23-4438-96ea-cbe5ae86dcfd" />

The filter affects both the asset grid and the folder hierarchy. Recognized top-level categories such as **Objects**, **Materials**, and **Scenes** help organize the library by type. Folders with other names are considered according to the content found inside them.

### Sort

| Option | Sorting Rule |
| --- | --- |
| **Name A-Z** | Asset name in ascending alphabetical order. |
| **Name Z-A** | Asset name in descending alphabetical order. |
| **First to last** | Asset file creation date, oldest first. |
| **Last to first** | Asset file creation date, newest first. |
| **Largest first** | Asset file size, largest first. |
| **Most used** | Usage count recorded by the plugin, highest first. |
| **Random** | Random order. Refreshing the collection may shuffle it again. |
| **Last used** | Recorded last-use time, most recent first. |

<img width="703" height="493" alt="6  Filter Sort 2" src="https://github.com/user-attachments/assets/fd87ede3-674b-488c-ba84-3c931ee2090b" />

**Largest first** measures file size, not the object's physical dimensions or polygon count. File creation dates may change when files are copied to another drive. Usage records belong to the library; they are not a global history of every action performed in Layout.

### Favorites

Click the star in the upper-right corner of a thumbnail to toggle its favorite status:

<img width="703" height="493" alt="6  Filter Favorites  2" src="https://github.com/user-attachments/assets/1c4b494d-a47f-4c65-a6f7-38365354893f" />

- **Gray:** the asset is not marked as a favorite.
- **Red:** the asset is marked as a favorite.

Enable **Favorites** to display favorites from the entire library, regardless of the currently selected folder. The content type filter still applies. Choose **Show all** to view favorite objects, materials, and scenes together.

Favorite status is saved in the library. Removing the star from an asset while **Favorites** is enabled removes that asset from the current view.

## 7. Thumbnails and Asset Selection

### Thumbnail Sizes

| Option | Thumbnail Area |
| --- | --- |
| **Small** | 135 × 135 pixels |
| **Medium** | 280 × 280 pixels |
| **Large** | 560 × 560 pixels |


<img width="945" height="629" alt="7  Thumbnails and Asset Selection  2" src="https://github.com/user-attachments/assets/7cc1ba15-d978-4dd1-be3f-7645b3044c15" />


Images fit inside the thumbnail area while preserving their aspect ratio. Non-square images may leave unused space. Changing the display size does not change the object, material, or scene.

### Selecting Assets

Click a thumbnail to select an asset. Use **Ctrl + click** to select separate items and **Shift + click** to select a range in the displayed order.

Selection uses a 1.5-pixel blue `#307FFF` border. Selected thumbnails also receive a blue `#307FFF` overlay with 70% transparency (30% opacity), inset 3 pixels from the selection border. The overlay applies to single and multiple selections, while the favorite star remains visible above it. The 3-pixel hover border uses `#2FAEFF` and remains visible when the cursor is over an already selected asset.

Multiple selection is used for operations such as copying, moving, and removing several assets. Dragging into the viewport uses the asset from which the drag began; it does not place every selected thumbnail as a batch.

### Set Thumbnail...

1. Select the asset.
2. Click **Set Thumbnail...** next to **Manage...**, or choose **Set Thumbnail** from the context menu.
3. Select an image file.

Supported formats are **PNG, JPG, JPEG, and BMP**, with a maximum file size of **16 MiB** and dimensions up to **8192 × 8192 pixels**. The thumbnail is stored inside the asset, so it does not depend on the original image remaining at its previous location.

This command operates on the active asset. It does not render a thumbnail automatically or assign images to multiple assets at once.

Without an assigned image, the plugin may display a simple geometric object preview or an indication that no preview is available.

## 8. Saving Content to the Library

### Save Object



1. Select the destination folder in the hierarchy.
2. Select one or more objects in Layout.
3. Click **Save Object**.
4. Check the status bar to confirm the result.

Each selected object is saved as a separate asset using its item name. If an asset with that name already exists, the plugin uses an available name rather than directly overwriting it.

The plugin first attempts to save an object copy through Layout. If that export fails, it may use transformed geometry from the current frame. In some situations, it may offer to use the original object file already saved on disk. That fallback excludes unsaved changes and requires confirmation.

**Save Object** does not replace **Save Scene**. To reuse a composition, animation, or collection of elements with scene information, use a scene asset.

### Save Material

1. Select the destination folder.
2. Open the **Surface Editor**.
3. Select the required surface.
4. Click **Save Material**.

The plugin saves the complete surface data, including material nodes, using the surface name. It saves the active surface, not every surface on the object.

A material may still reference external images or other resources. Saving the asset does not guarantee that those dependencies are copied inside it.

### Save Scene

1. Prepare the scene in Layout.
2. Select the destination folder in the library.
3. Click **Save Scene**.
4. Assign a thumbnail to make the scene easy to identify.

A copy of the scene is saved together with the Content Directory available when it is saved. **Objects and textures remain linked to the project files.** A scene asset is not, by itself, a self-contained package containing all project dependencies.

## 9. Placing Objects in the Scene

### Drag and Drop

1. Choose a drag representation.
2. Press and hold the left mouse button over an object thumbnail.
3. Drag it into a 3D viewport in Layout.
4. Adjust its placement, rotation, or scale if needed.
5. Release the mouse button to load and place the object.

A preview representation is displayed during the drag. The object is loaded when the operation is confirmed. Press **Esc** before confirming to cancel.

The destination must be a valid 3D viewport. UV and schematic views are not placement destinations.

### Reusing an Object Already in the Scene

The first placement loads a regular object from the library asset. If a corresponding object is already present, releasing the drag opens a simple **native LightWave context menu**:

| Option | Result |
| --- | --- |
| **Instance** | Creates a linked instance referencing the matching scene object. |
| **Duplicate** | Clones the matching object already in the scene and places the new copy at the drop point. |
| **Cancel** | Cancels the placement. |

<img width="1492" height="814" alt="Drag Instance" src="https://github.com/user-attachments/assets/f6657f62-99ad-4823-ba98-fe695003acf2" />

During a viewport drop, the object preview stays visible at the chosen position while this menu is open. It remains frozen while you choose **Instance**, **Duplicate**, or **Cancel**, then disappears when the operation completes or is cancelled.

There is no additional settings dialog. The source is selected automatically, prioritizing the recorded library asset identity, then the matching native file, then the object name. If several equally ranked matches exist, the first matching item in scene order is used. Nulls, Scene List folders, and instance carriers without their own mesh are excluded as geometry sources.

**Instance** uses LightWave's item-instancing SDK through a handler included in the same plugin file. It does not require the `ObjInstancingEnable` command. A separate carrier item controls placement, rotation, and scale while referencing the source geometry. Keep both the source object and the Content Library plugin available when reopening or rendering the scene. Renderer support for LightWave item instances is required.

New instances use the asset name followed by `_inst`, for example `Sofa_002_inst`. They start in **Wireframe** display mode. You can change the instance carrier's display mode afterward through LightWave's item display controls; the instance follows that setting. This viewport setting does not replace the source geometry used for rendering.

The handler saves the source reference with the scene and processes LightWave item-ID changes. Removing the source removes the geometry supplied by the instance rather than substituting a different object. Instance placement uses the carrier's world transform, including its parent hierarchy.

The drop point and drag adjustments are applied to the newly created item; the existing source is not moved. A selected Scene List folder continues to determine the new item's destination folder. The same menu is available for repeated objects added by double-click at the origin.

### Drag Representation Modes

| Mode | Purpose |
| --- | --- |
| **Bounding Box** | Displays a box matching the object's proportions. This is the most economical option for demanding scenes. |
| **Wireframe** | Displays the preview geometry as lines. |
| **Shaded Solid** | Displays a solid shaded representation. This is the initial setting. |

These options affect the drag preview, not the final geometry loaded into the scene. The shaded representation is optimized and should not be confused with a full render of the object and its materials.

### Snap to mesh

When **Snap to mesh** is enabled, the plugin searches for geometry beneath the cursor and uses the intersection point for placement. A bounding box volume is not treated as the final contact surface.

On horizontal surfaces, such as floors and tabletops, the object's original orientation is preserved. On side-facing or sloped surfaces, the asset's local forward direction is used to calculate alignment with the surface normal, using the plugin's inverted forward-facing convention.

Placement depends on the object's origin and pivot. This is not a physics simulation: it does not guarantee that the entire base rests on the surface or prevent every intersection. Prepare the object origin in Modeler to match the intended support point.

### Reference Plane Placement and Grid snap

If no mesh contact is found, or **Snap to mesh** is disabled, the object is placed on the view's reference plane.

**Grid snap** rounds that position to the grid spacing. It does not force a point already found on a mesh to move to a different grid position.

### Rotating During a Drag

Keep the left mouse button held, press **Shift**, and move the mouse horizontally. The object rotates in **Heading**: moving right decreases the Heading adjustment, and moving left increases it. The status bar displays the rotation value.

While holding **Shift**, also hold **Alt** to snap the Heading adjustment to **90-degree increments**. Continue moving horizontally to rotate in either direction. Release **Alt** while keeping **Shift** held to return to continuous rotation.

When you release **Shift**, the cursor returns to the position where the adjustment began, allowing you to continue choosing the placement location.

### Scaling During a Drag

Keep the left mouse button held, press **Ctrl**, and move the mouse:

- Move **right** to increase the scale.
- Move **left** to decrease the scale.

Scaling is uniform across all three axes. The status bar displays the percentage. When you release **Ctrl**, the cursor returns to the starting point of the adjustment and placement resumes.

These controls use horizontal mouse movement, not combinations with the keyboard arrow keys.

### Double-Click: Scene Origin

Double-clicking an object asset with the left mouse button adds it relative to the world origin **(0, 0, 0)**. The geometry may still be offset from the origin, depending on how the object was built.

Double-click placement uses the same project destination as drag and drop: the object file is extracted into `Objects` under **Scene LWO**, or next to the library asset if no project root is selected.

## 10. Replacing Objects

1. Select **exactly one object** in Layout.
2. Right-click the desired object asset in the library and choose **Replace Object**.
3. Confirm with **Yes**, or cancel with **No**.

You can also request replacement by **double-clicking the middle mouse button** over the object asset.

The confirmation asks: **Are you sure you want to replace the selected object?**

This operation uses Layout's object replacement command. It acts on the selected item rather than creating an independent placement. Check the result afterward, particularly when the original and replacement objects have different layers, pivots, or structures.

Material and scene assets cannot be used as object replacements through this command.

## 11. Applying and Restoring Materials

### Dragging a Material onto a Surface

1. Identify the target surface in the viewport.
2. Drag the material thumbnail over a polygon on that surface.
3. Release the mouse button.
4. Check the status bar for confirmation.

The plugin identifies the object and the surface assigned to the polygon beneath the cursor. Applying the material replaces the data for the **entire surface**. Every polygon using that surface may be affected. This is not localized painting restricted to the area where the mouse was released.

The material is applied **when the mouse button is released**. A drag indicator does not mean the surface has already changed. Press **Esc** to cancel before confirming the drop.

<img width="1879" height="1119" alt="Drag drop Material" src="https://github.com/user-attachments/assets/fd03f77d-c74e-4d22-b651-3bf506728e89" />

### Applying Through the Surface Editor

1. Open the **Surface Editor**.
2. Select the surface on the object you want to change.
3. Double-click the library material with the left mouse button.

This method is useful when you want to select a surface explicitly, including surfaces that are difficult to target in the viewport.

### Native and Octane Materials

The plugin saves and copies surface data, including renderer-specific nodes. To use an Octane material, the required Octane components must be available in LightWave, and you must use a compatible rendering setup.

The plugin does not automatically convert Octane materials to native materials or native materials to Octane. It should not be treated as an automatic validator of the active renderer. Textures, third-party nodes, and other resources required by the material must be available.

### Restore last material

Before applying a material, the plugin saves a copy of the target surface. Click **Restore last material** to restore that copy.

This command restores the last material change backed up by the plugin. It is not an unlimited Undo history. It depends on the target object and surface still being available and identifiable.

After accepting a material change, save the object in Layout to keep that change in the native file. Saving only the scene should not be treated as a substitute for saving the object's surface data.

## 12. Opening and Adding Scenes

Drag a scene asset into a viewport. When you release the mouse button, choose:

| Option | Result |
| --- | --- |
| **Open Scene** | Opens the library scene in place of the current scene. |
| **Add to Scene** | Imports content into the scene that is already open. |
| **Cancel** | Cancels the operation. |

### Open Scene and Content Directory

Save your current work before opening another scene. If the asset has a recorded Content Directory that differs from the active path, the plugin displays **Change Content Directory?**.

- **Yes:** changes the Content Directory to the recorded location before opening the scene.
- **No:** keeps the current Content Directory.

This choice affects how relative paths to objects, images, and other resources are resolved. If you choose **Yes** and the recorded folder does not exist, that location must be restored or made available.

Older assets without a recorded Content Directory cannot trigger the same prompt based on a stored location.

### Add to Scene

Choosing **Add to Scene** opens a dialog with these options:

| Option | Initial State | Effect When Enabled |
| --- | --- | --- |
| **Import Cameras** | Disabled | Includes cameras from the source scene. |
| **Import Lights** | Disabled | Includes lights from the source scene. |

Confirm to import the content, or cancel to leave the current scene without that import. This operation adds content; it should not be treated as a guarantee that every global setting in the current scene will be replaced.

The Content Directory prompt described above belongs to the **Open Scene** workflow. When importing, check that the source content's required paths remain accessible.

## 13. Managing Assets and Folders

### Asset Context Menu

Right-click a thumbnail to open its context menu.

| Command | Purpose |
| --- | --- |
| **Rename** | Renames the active asset while preserving its file extension. |
| **Set Thumbnail** | Chooses an image for the active asset. |
| **Delete** | Deletes the active asset after confirmation. |
| **Remove selected** | Deletes the selected assets after confirmation. |
| **Send to** | Moves the selected assets to a library folder. |
| **Copy to** | Copies the selected assets to another library folder. |
| **Replace Object** | Replaces the object selected in Layout; available for object assets. |
| **Open Location** | Opens the asset's containing folder in Windows File Explorer. |

**Send to** and **Copy to** provide destinations from the folder hierarchy. **Open Location** opens the asset's location in the library, which is not necessarily the location of the original object used to create it.

### Dragging Assets into Folders

Select one or more assets and drag them onto a folder in the hierarchy. When you release the mouse button, choose **Move**, **Copy**, or **Cancel**.

**Move** changes the files' location. **Copy** keeps the originals and creates copies. Name conflicts or invalid destinations may cause some items to be skipped. The status bar reports how many items were processed and skipped.

### Folder Context Menu

| Command | Purpose |
| --- | --- |
| **New Folder** | Creates a subfolder inside the active folder. |
| **Rename** | Renames the active folder. |
| **Delete** | Deletes the active folder if it is empty, after confirmation. |
| **Open Location** | Opens the folder in Windows File Explorer. |

To move a folder, drag its name onto another folder in the hierarchy. Selected folders can be moved together.

A folder cannot be moved inside itself or one of its descendants. The library root cannot be moved or deleted using these folder management commands.

### Manage...

| Command | Purpose |
| --- | --- |
| **Rename Folder** | Renames the active folder. |
| **Move Folder...** | Chooses another destination for the active folder within the library. |
| **Delete Empty Folder** | Deletes the active folder, provided it is empty. |
| **Rename Asset** | Renames the active asset. |
| **Move Asset...** | Moves the active asset to another library folder. |
| **Remove Sel Assets** | Provides removal of the active asset. To remove several assets together, use **Remove selected** in the context menu or **Delete** with the asset grid focused. |

### Entering Names

Name entry dialogs receive focus automatically so you can start typing without first clicking the input field.

- **Enter:** accepts the text and closes the dialog, performing the operation if the name is valid.
- **Esc:** cancels and closes the dialog.

Windows filename restrictions apply. Empty names, reserved characters, and conflicts with existing files or folders may prevent the operation.

### Deletion and the Next Selection

Deletion requires confirmation before files are removed. Files are deleted directly; do not rely on the Recycle Bin or Layout's Undo to recover deleted assets.

After an asset is removed, selection moves to an available adjacent asset. After an empty folder is removed, an adjacent sibling folder is selected. If no sibling exists, the parent folder is selected. The expansion state of the remaining branches is preserved.

## 14. Integration with 3A_Scene List

When **one folder recognized by 3A_Scene List** is selected, newly added objects can be placed inside it while retaining their placement in the scene.

1. Select the required folder in **3A_Scene List**.
2. Drag an object from Content Library to the desired location in the viewport.
3. The object joins the selected folder while preserving its world placement.

This behavior does not apply simply because an ordinary object is selected. It also does not apply to a generic Null without Scene List's folder identification.

During **Add to Scene**, newly imported top-level items can also be attached to the selected folder. The imported content's internal hierarchy is preserved; its children are not all reparented directly to the folder.

## 15. Cache and Performance

The plugin reuses thumbnails in memory and maintains a local disk cache. This reduces repeated image decoding while browsing and between sessions.

Cache entries are checked against the asset's path, file size, and modification time. A changed image may therefore be loaded again. The cache is managed automatically and may discard older entries as it grows.

Thumbnail loading takes place in the background, prioritizing visible content. However, initially scanning a library, extracting objects, and evaluating a scene in Layout still require processing time.

For large scenes:

1. Choose **Bounding Box** when you do not need a detailed shape preview while dragging.
2. Enable **Snap to mesh** when placement on geometry is required; disable it when the reference plane is sufficient.
3. Keep the library and project on a local drive with good read performance.
4. Avoid repeatedly refreshing the library during a loading operation.
5. Wait for the completion message in the status bar before starting another operation that depends on it.

The thumbnail cache does not eliminate the time LightWave needs to load geometry, resolve textures, or evaluate the scene. Constant response times cannot be guaranteed for scenes of every size.

## 16. Keyboard and Mouse Reference

**LMB** = left mouse button; **RMB** = right mouse button; **MMB** = middle mouse button.

| Context | Action or Key | Result |
| --- | --- | --- |
| Folder name | LMB | Selects the folder without expanding the branch. |
| Folder arrow | LMB | Expands or collapses the folder individually. |
| Folder arrow | Ctrl + LMB | Expands or collapses the branch and its descendants. |
| Folder names | Ctrl + LMB | Selects separate folders. |
| Folder names | Shift + LMB | Selects a visible range. |
| Focused hierarchy | Right Arrow / Left Arrow | Expands / collapses the active folder. |
| Thumbnails | LMB | Selects an asset. |
| Thumbnails | Ctrl + LMB | Adds to or removes from the selection. |
| Thumbnails | Shift + LMB | Selects a range. |
| Object asset | Double LMB | Adds the object relative to the world origin. |
| Material asset | Double LMB | Applies the material to the surface selected in the Surface Editor. |
| Object asset | Double MMB | Requests replacement of the object selected in Layout. |
| Asset or folder | RMB | Opens the context menu. |
| Object being dragged | Shift + horizontal mouse movement | Adjusts Heading: left increases it; right decreases it. |
| Object being dragged | Shift + Alt + horizontal mouse movement | Adjusts Heading in 90-degree increments. |
| Object being dragged | Ctrl + horizontal mouse movement | Adjusts uniform scale. |
| Active drag | Esc | Cancels before confirmation. |
| Focused asset grid | Delete | Requests deletion of selected assets. |
| Focused hierarchy | Delete | Requests deletion of the active folder if it is empty. |
| Name dialog | Enter | Accepts and closes. |
| Name dialog | Esc | Cancels and closes. |
| Search field | X | Clears the search text. |

## 17. Workflow Examples

### Building a Furniture Collection

1. Create an `Objects` folder and a `Furniture` subfolder.
2. Select the objects in Layout and use **Save Object**.
3. Assign a thumbnail to each asset.
4. Mark frequently used items as favorites.
5. Select the project root in **Scene LWO** before placing objects. The plugin creates or reuses its `Objects` subfolder.

### Trying Different Finishes

1. Save surfaces using **Save Material** in a `Materials` folder.
2. Select a target surface in the Surface Editor.
3. Double-click the required material.
4. Use **Restore last material** if you want to return to the previous backed-up surface state.
5. Save the object when you accept the finish.

### Reusing a Composition

1. Prepare a scene containing the elements you want to reuse.
2. Save it using **Save Scene**.
3. Open the destination scene.
4. Drag the scene asset into the viewport and choose **Add to Scene**.
5. Enable **Import Cameras** or **Import Lights** only if you want to include those elements.

## 18. Troubleshooting

| Symptom or Message | Check and Suggested Action |
| --- | --- |
| The library appears empty | Check **Library**, the selected folder, the content type filter, and **Favorites**. Use **Refresh** after external changes. |
| A `.lwo` file does not appear in the grid | A native object file is not automatically a library asset. Load it in Layout and use **Save Object**. |
| Search cannot find a newly added item | Refresh the library and allow the name index to update. |
| A thumbnail is missing | Assign an image with **Set Thumbnail...** and check its format, dimensions, and file size. |
| **No mesh hit. Drop the material directly on a polygon mesh.** | Release over a visible polygon surface in a 3D viewport. Alternatively, select the target in the Surface Editor and apply the material by double-clicking. |
| A material affects more of the object than expected | The operation replaces the entire surface. Check which polygons share that surface. |
| An Octane material does not look as expected | Check the Octane components, nodes, renderer, and texture paths. There is no automatic conversion between renderers. |
| **Restore last material** does not restore the surface | Check that a previous application was backed up and that the target object and surface still exist. |
| An object is placed above or below its support | Check its origin and pivot in Modeler. Snapping does not automatically calculate the object's physical base. |
| Dragging is slow | Try **Bounding Box**, assess whether mesh snapping is needed, and check geometry loading and scene evaluation times. |
| Saving or moving fails | Check write permissions, whether the destination exists, and filename conflicts. |
| A folder cannot be deleted | The folder must be empty. Check for extracted native files and other files not displayed as assets. |
| **Replace Object** does not run | Select exactly one object in Layout and use an object asset. |
| A scene opens with missing objects or textures | Check the Content Directory and the availability of referenced external files. |
| Copying or moving skips items | Check filename conflicts and the source and destination folders. Read the processed/skipped count in the status bar. |

If Layout closes unexpectedly, record the operation, the asset involved, and the LightWave and renderer configuration. Preserve a copy of the project and any available diagnostic logs before repeating the test.

Local preferences, cache files, and logs are stored in `%LOCALAPPDATA%\3A_Content Library`. Diagnostic files may include `startup.log`, related to plugin startup, and `material-drop.log`, related to material drag-and-drop operations. These logs help identify the stage at which an issue occurred; they do not replace the project files.

## 19. Backups and Moving Projects

To back up the library, copy the folder specified in **Library**, including hidden files. The `.3a-library-index` file stores favorites and usage records associated with relative asset paths.

When moving a project, also preserve:

- The native files extracted beneath **Scene LWO**, including its `Objects`, `Scene`, and `Materials` subfolders.
- Native scene files and their Content Directories.
- Images, textures, and other external resources.
- Plugins and nodes required by the materials and objects.

Do not delete extracted native files simply because the corresponding asset remains in the library. Saved scenes may reference those extracted files. The thumbnail cache can be regenerated, but it does not replace assets or project files.

---

This manual describes the features of **3A_Content Library**. Command labels match the plugin interface.
