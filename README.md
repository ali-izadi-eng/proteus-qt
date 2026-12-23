# ProteusClone

An electronic circuit design and simulation application inspired by Proteus, developed using **C++17** and **Qt**.

> The user interface (buttons, menus, and labels) is entirely in English. Code comments are currently written in Persian for documentation purposes.

---

## Screenshots

<p align="center">
  <img src="screenshots/photo_1_2026-12-23_06-41-51.jpg" width="32%">
  <img src="screenshots/photo_2_2026-12-23_06-41-51.jpg" width="32%">
  <img src="screenshots/photo_3_2026-12-23_06-41-51.jpg" width="32%">
</p>

---

## Project Structure

The project follows a modular architecture, where each feature is organized into its own dedicated directories and files. Modules are connected through header inclusions (`#include`).

This structure is designed to support future expansion without introducing unnecessary dependencies between components.

```text
ProteusClone/
├── CMakeLists.txt
├── README.md
└── src/
    ├── main.cpp                          # Application entry point
    │
    ├── core/                             # Core logic, independent of the UI
    │   ├── PageSize.h/.cpp                # Standard page dimensions (A4, A3, etc.)
    │   ├── Project.h/.cpp                 # Project/document data model
    │   ├── ProjectManager.h/.cpp          # Project creation, loading, and management
    │   ├── RecentProjectsManager.h/.cpp   # Recent projects management (QSettings)
    │   ├── ComponentCatalog.h/.cpp        # Static component catalog (type, category, name)
    │   ├── LogicTypes.h/.cpp              # High/Low/Undefined logic levels and global thresholds
    │   ├── LogicGateModel.h/.cpp          # Behavioral models for AND/OR/NOT/XOR/NAND gates
    │   └── DFlipFlopModel.h/.cpp          # Edge-triggered D Flip-Flop behavioral model
    │
    └── ui/
        ├── AppController.h/.cpp           # Main application coordinator (menu ↔ editor transitions)
        ├── AppStyle.h/.cpp                 # Global QSS stylesheet and application color palette
        │
        ├── startmenu/                     # Module 1: Start Menu
        │   ├── StartMenuWindow.h/.cpp      # Main start menu window
        │   ├── NewProjectDialog.h/.cpp     # New Project dialog and page size selection
        │   └── RecentProjectsListWidget.h/.cpp  # Recent projects list widget
        │
        ├── library/                       # Module 3: Component Library Management
        │   ├── ComponentSymbolPainter.h/.cpp    # Standard schematic symbol rendering
        │   ├── SchematicPreviewWidget.h/.cpp    # Selected component schematic preview
        │   ├── OverviewPanel.h/.cpp             # Mini overview panel above DEVICES
        │   ├── ComponentLibraryPanel.h/.cpp     # DEVICES panel: P/L modes, search, and category tree
        │   └── ActiveComponentsPanel.h/.cpp     # Active components list for quick access and placement
        │
        └── editor/                        # Modules 2, 4, 5, and 10: Canvas, Interaction, Wiring, Undo/Redo
            ├── DesignScene.h/.cpp          # Grid, snapping, canvas, wire registry, and safe deletion
            ├── DesignView.h/.cpp           # Zoom, pan, placement, pin hover, wiring, and deletion
            ├── PlaceholderComponentItem.h/.cpp  # Component instances: designator/value, rotation, mirroring
            ├── WireItem.h/.cpp                   # Wire with automatic 90-degree routing
            ├── JunctionDotItem.h/.cpp            # Electrical junction dot
            ├── UndoManager.h/.cpp                # JSON snapshot-based Undo/Redo stack
            ├── ComponentPropertiesDialog.h/.cpp # Component properties dialog (double-click)
            ├── PropertiesPanel.h/.cpp           # Selected component properties panel
            └── MainEditorWindow.h/.cpp          # Main editor window (Toolbar + Docks + StatusBar)
```

Future modules, such as `core/simulation` for an actual simulation engine and voltage/current calculations based on the existing wire graph, can be added as independent subdirectories following the same architecture.

---

## Implemented Features

### Module 1 — Start Menu

- ✅ Create new projects using a dialog that prompts for a project name.
- ✅ Open existing projects through a native file dialog.
- ✅ Select standard page sizes (A4, A3, A2, A1, A0) or define custom dimensions.
- ✅ Select portrait or landscape page orientation.
- ✅ Maintain a persistent recent projects list with options to open or remove entries.

### Module 2 — Main Canvas and Design Environment

- ✅ Configurable grid with major and minor lines that dynamically respond to zoom levels.
- ✅ Snap-to-Grid functionality when moving components, with an option to enable or disable snapping.
- ✅ Mouse-wheel zooming from 10% to 800%, anchored to the cursor position.
- ✅ Canvas panning using the middle mouse button or directional toolbar buttons.
- ✅ Real-time X/Y coordinate display in millimeters, with a visible coordinate origin marker.
- ✅ **Bonus Features:**
  - Toolbar
  - Editable component properties panel (X/Y coordinates)
  - Status bar displaying coordinates and zoom percentage
  - Project saving and restoration
  - Keyboard shortcuts:
    - `Ctrl+N`: New Project
    - `Ctrl+O`: Open Project
    - `Ctrl+S`: Save Project
    - `Ctrl+-`: Zoom Out
    - `Ctrl+0`: Reset Zoom

### Module 3 — Component Library Management

- ✅ Structured component categories using a Tree View:
  - Analog
  - Digital
  - Power Sources
  - Converters
  - Connectors
- Each category has its own dedicated color.
- ✅ Real-time search by component name or category, with a `No components found` message when no results are available.
- ✅ Schematic preview displaying actual circuit symbols, including:
  - Zigzag resistor symbols
  - Diode symbols
  - Inductor coils
  - Digital logic gates
- The preview is displayed inside a colored panel with a category badge.
- ✅ Active Components List:
  - Add components through double-clicking or the `Add to Active List` button.
  - Remove components using the right-click context menu.
  - Select an active component to arm it for placement.
  - Click on the canvas to place the component at the exact location, with grid snapping applied.
  - Press `Esc` to cancel placement.
- ✅ Component symbols displayed on the canvas are generated from the same component library, ensuring visual consistency.
- ✅ Global application stylesheet with a modern color palette, including a dark toolbar/status bar and blue accent color (`#4c6ef5`).
- All button and menu labels are displayed in English.

---

## UI Redesign — Inspired by Proteus 8 Professional

The overall application interface was redesigned based on a Proteus 8 Professional reference screenshot.

- ✅ Complete menu bar with 11 menus:
  - File
  - Edit
  - View
  - Tool
  - Design
  - Graph
  - Debug
  - Library
  - Template
  - System
  - Help

  Only File, View, and Help currently have functional implementations. The remaining menus are visual placeholders.

- ✅ `Schematic Capture` tab positioned above the canvas, similar to the document tabs in Proteus.
- ✅ Horizontal toolbar featuring Proteus-inspired icons. Unicode characters and emojis are currently used instead of dedicated icon assets.
- Includes a `Base Design` combo box.
- ✅ Vertical toolbar on the left with drawing and editing tools:
  - Selector
  - Component
  - Junction
  - Wire Label
  - Line
  - Box
  - Circle
  - Arc
  - Polygon
  - Terminal
  - Pin
  - Graph
  - Tape Measure

  Tools use exclusive radio-button behavior. Currently, only the Selector tool has a functional implementation, allowing users to cancel component placement mode.

- ✅ Canvas redesigned with:
  - Warm beige background
  - Dotted grid instead of continuous grid lines
  - Blue page border
  - Blue diamond-shaped coordinate origin marker

- ✅ DEVICES panel featuring:
  - Overview panel with a live canvas preview and a 0° rotation indicator.
  - **P Mode (Pick):** Categorized component list.
  - **L Mode (Library):** Flat alphabetical component list.

- ✅ Status bar featuring:
  - Play/Pause/Stop simulation controls (disabled until the simulation engine is implemented).
  - `No Messages` indicator.
  - Sheet name (`Root sheet 1`).
  - Real-time coordinates (`+X +Y mm`).

- ✅ Global light theme with a gray/beige color scheme and blue highlights, replacing the previous dark theme.

---

## Reported Bug Fixes

### Grid Visibility Issue

- 🐛→✅ The grid was previously invisible because grid points were rendered with a fixed radius in scene coordinates.

  During the initial Fit-to-View operation, which typically zooms out to display the entire A4 page, the points became smaller than half a device pixel and effectively disappeared.

  This was fixed by using a cosmetic pen with a constant width of 1.8 device pixels and rendering points through `drawPoint()`.

  As a result, grid points remain clearly visible regardless of the zoom level.

### Portrait/Landscape Radio Button Visibility

- 🐛→✅ Portrait and Landscape radio buttons were previously difficult to identify and interact with.

  This was caused by a known Qt behavior: applying a global QSS stylesheet can remove the default appearance of radio button and checkbox indicators unless they are explicitly styled.

  The following indicators now have explicit styling for normal, hover, and checked states:

  - `QRadioButton::indicator`
  - `QCheckBox::indicator`

---

## Enhanced Start Menu

The start menu was visually enhanced with additional elements:

- ✅ A row of actual schematic symbols from the component library, including resistors, capacitors, diodes, transistors, AND gates, and AC sources.
- ✅ A feature list highlighting implemented application capabilities:
  - Schematic Capture
  - Grid / Snap / Zoom / Pan
  - Component Library
  - Component Editing
- ✅ Application version displayed at the bottom of the window:

  `ProteusClone v0.1`

---

## Module 4 — Component Editing and Interaction

- ✅ **Component Placement:** Clicking on the canvas after selecting an item from the Active Components List creates a new component instance at the selected coordinates.

  Placement mode remains active until explicitly canceled using `Esc` or the Selector tool, allowing multiple instances of the same component to be placed consecutively.

- ✅ **Single and Multiple Selection:**
  - Single selection by clicking.
  - Multiple selection by dragging a selection rectangle around components.

  Both behaviors are provided by the built-in `QGraphicsView` selection system. Selected components are highlighted with an orange outline.

- ✅ **Drag and Drop:** Components can be moved across the canvas with automatic grid snapping.

- ✅ **90°, 180°, and 270° Rotation:**

  Components can be rotated clockwise or counterclockwise through:
  - Toolbar actions
  - Right-click context menu
  - Direct invocation of `rotateStep()`

  Rotation is implemented using a unified `QTransform`, ensuring that pin coordinates returned by `scenePinPositions()` remain accurate and ready for the wiring system.

- ✅ **Horizontal and Vertical Mirroring:** Implemented using the same `QTransform` mechanism.

- ✅ **Component Deletion:** Components can be deleted using the `Delete` key or the right-click context menu.

- ✅ **Component Properties Dialog:**

  Double-clicking a component opens `ComponentPropertiesDialog`.

  The dialog always includes a Designator field (e.g., `R1`). The Value field is displayed only for components with meaningful technical values.

  Examples include:
  - Resistance for resistors
  - Voltage for power sources
  - Model for diodes and transistors

  Ground symbols, connectors, and logic gates do not currently have a Value field.

- ✅ **Component Operations Toolbar:**

  The component toolbar includes:
  - Rotate clockwise
  - Rotate counterclockwise
  - Horizontal mirror
  - Vertical mirror
  - Delete
  - Properties

  These actions are enabled only when a component is selected.

- ✅ **Properties Panel:**

  The side Properties panel displays the selected component's Designator and Value.

  It is automatically updated after the properties dialog is closed.

  Component designator counters (R1, R2, etc.) are reset when a new project is created or opened within the same application session.

---

## Module 5 — Wiring and Electrical Connections

### Additional Bug Fixes

Two important issues were fixed following user feedback:

**1. Multiple Logic Gate Input Pins**

Previously, AND, OR, NAND, and XOR gates displayed two separate input lines in their schematic symbols but exposed only one actual connectable input pin.

This has been corrected.

- `localPinPoints()` now returns the actual number of input pins based on `gateModel()->inputCount()`.
- One output pin is also provided.
- The graphical symbol is rendered consistently with the actual pin layout through `ComponentSymbolPainter::paint`, which now accepts the `inputCount` parameter.
- The output pin always retains index 0, preventing existing wires from becoming disconnected when the number of inputs is changed through the properties dialog.

**2. Manual Wire Waypoints**

Users can now click multiple times on empty canvas areas while drawing a wire to define consecutive manual 90-degree routing points.

- `WireItem::addWaypoint()` registers new waypoints.
- Pressing `Esc` removes only the most recently added waypoint instead of canceling the entire wire.
- `removeLastWaypoint()` handles this behavior.
- Waypoints are also serialized and restored through project saving and Undo/Redo operations.

### Wiring Features

- ✅ **Automatic Pin Detection:**

  When the cursor approaches a component pin in Selector mode, the pin is highlighted in orange and visually enlarged.

  No separate wiring tool is required.

- ✅ **Smart 90-Degree Wiring:**

  Clicking a highlighted pin starts the wiring process.

  A dashed preview line follows the cursor, and clicking another pin completes the connection.

  The routing algorithm automatically calculates an L-shaped path using horizontal-then-vertical Manhattan routing.

  Pressing `Esc` or right-clicking cancels the wiring operation.

- ✅ **Junction Dots:**

  When a new wire terminates exactly on the path of an existing wire, rather than on a component pin, a solid green junction dot is created.

  This explicitly represents an electrical connection between the two wires.

  Simply crossing two wires without clicking precisely at their intersection does not create a junction.

- ✅ **Dynamic Wire Routing:**

  When a component is moved, rotated, or mirrored, all wires connected to its pins automatically recalculate their routes while preserving 90-degree angles.

  This is implemented through a component-to-connected-wires mapping in `DesignScene`, with automatic notifications during `itemChange`, rotation, and mirroring operations.

- ✅ **Wire Deletion:**

  Individual wires can be selected by clicking and deleted using the `Delete` key or right-click context menu.

  Deleting a component automatically removes all wires connected to it.

- ⚠️ **Known Limitation — Junction Positioning:**

  Junction dots are initially fixed at their creation positions.

  If the host wire changes its route later due to movement of a connected component, the junction does not automatically follow the new route.

  Safe deletion of components and their connected wires without double-deletion is ensured through a two-phase algorithm in `DesignScene::deleteItems()`.

---

## Module 6 — Component Library Foundation

This module consists of two separate parts:

1. Expanding the visual component library with the required components.
2. Implementing behavioral models in the Core layer for logic gates and D Flip-Flops.

These behavioral models provide the foundation for a future full simulation engine.

### Component Categories

- ✅ **Power Sources:**
  - Ground
  - DC Voltage Source
  - Battery
  - Clock Generator (Pulse)

  Each component has a dedicated schematic symbol. The pulse generator uses a circular symbol with a square-wave representation.

- ✅ **Passive Components:**
  - Resistor
  - Capacitor

- ✅ **Interactive and Output Components:**
  - Switch
  - Push Button
  - LED (with a Color property)
  - 7-Segment Display

  These components are organized under a new category named `Interactive & Output`.

- ✅ **Logic Gates and Sequential Components:**
  - AND
  - OR
  - NOT
  - XOR
  - NAND
  - D Flip-Flop

  All components use appropriate schematic symbols.

  For example:
  - XOR is represented as an OR gate with an additional curved input line.
  - NAND is represented as an AND gate with an inversion bubble at its output.

### Behavioral Models

- ✅ **Logic Gate Behavioral Model (`Core::LogicGateModel`):**

  Each logic gate supports configurable input counts and propagation delays.

  The input count can be configured through the properties dialog, allowing N-input implementations of AND, OR, NAND, and XOR gates.

- ✅ **Undefined Logic Level Handling:**

  A shared class named `Core::LogicReference` maintains global High/Low voltage thresholds.

  Inputs falling within the intermediate Undefined voltage range cause the entire gate output to become Undefined.

  The standard project warning is generated:

  `Floating input detected.`

- ✅ **D Flip-Flop Behavioral Model (`Core::DFlipFlopModel`):**

  The D Flip-Flop captures the value of D at Q only on the rising edge of the clock (Low → High transition).

  Its behavior is independent of the frame rate because it compares the previous and current clock levels rather than relying on elapsed time.

### Current Simulation Limitations

- ⚠️ **Behavioral Models Are Not Yet Connected to the Wire Graph:**

  These models are currently pure behavioral classes independent of the UI.

  They are not yet connected to the actual wiring graph.

  Consequently:
  - They do not read live voltage values from wires.
  - LEDs do not illuminate based on circuit simulation.
  - 7-Segment Displays do not yet display simulated output.

  Connecting the behavioral models to the wiring graph and implementing a discrete-time simulation loop requires a separate simulation engine module.

- ⚠️ **Two-Pin Component Architecture:**

  The current component architecture supports only two pins (left and right).

  A real 7-Segment Display requires eight independent pins.

  Supporting this component correctly requires extending the architecture to support multi-pin components.

  At present, the 7-Segment Display has a visually correct schematic symbol but only two symbolic pins rather than a fully functional eight-pin implementation.

---

## Module 10 — File Management and Application Features

- ✅ **Full Project Serialization and Restoration:**

  Unlike earlier implementations that stored only project metadata (name and page dimensions), the current implementation serializes the entire canvas.

  `MainEditorWindow::serializeSchematic()` converts the following data into JSON:

  - All components, including:
    - Designator
    - Value
    - Position
    - Rotation
    - Mirroring
    - Logic gate configuration
  - All wires, including:
    - Connected pins
    - Junctions

  The serialized data is stored in a `.pproj` project file.

  `applySchematic()` performs the reverse operation and reconstructs the complete design when the project is reopened.

- ✅ **Save Functionality:**

  Pressing `Ctrl+S` or clicking Save overwrites the existing project file when the project has already been saved.

  If the project has not been saved before, a file selection dialog is displayed.

  The operating system handles overwrite confirmation for duplicate filenames.

- ✅ **Bonus Feature — Save As:**

  Projects can be saved to a custom location using the Save As dialog.

  Keyboard shortcut: `Ctrl+Shift+S`.

- ✅ **Full Undo/Redo System:**

  Implemented using a JSON snapshot-based approach.

  Before every structural modification, a complete JSON snapshot is stored in the `UndoManager` stack.

  Supported operations include:
  - Component placement
  - Component deletion
  - Rotation
  - Mirroring
  - Property editing
  - Wiring
  - Mouse-based component movement

  The history is limited to 50 steps to balance usability and memory consumption.

  Keyboard shortcuts:
  - `Ctrl+Z`: Undo
  - `Ctrl+Shift+Z`: Redo

  Undo/Redo availability is synchronized between the toolbar and Edit menu.

- 🐛→✅ **Critical Undo/Redo Pointer Bug Fixed:**

  Since Undo/Redo clears and reconstructs the entire scene, the Properties panel and interaction states in `DesignView` could retain pointers to deleted scene items.

  This resulted in dangling pointers and potential crashes.

  The issue was resolved by introducing:

  - `PropertiesPanel::clearSelection()`
  - `DesignView::resetInteractionState()`

  Both methods are called immediately after a complete scene reset.

- ✅ **Image Export:**

  The design canvas can be exported as PNG or JPG.

  The exported image includes the complete visual appearance of the canvas, including:
  - Beige background
  - Grid
  - Blue page border

  Rendering is performed using `QGraphicsScene::render()` onto a `QImage`.

- ⚠️ **Run State Persistence — Not Yet Implemented:**

  Saving and restoring the simulation runtime state is outside the scope of the current implementation because a live simulation engine has not yet been developed.

  See the simulation limitations described in Module 6.

---

## Build Instructions

### Requirements

- CMake 3.16 or later
- A C++17-compatible compiler
- Qt 5 or Qt 6 (Widgets module)

### Build

```bash
mkdir build
cd build

cmake ..
cmake --build .
```

After a successful build, the `ProteusClone` executable will be generated.

---

## Project File Format (`.pproj`)

The `.pproj` file uses JSON as its underlying data format.

It consists of two main sections:

1. **Project Metadata:** Stored at the root level, including project name, page size, and creation date.
2. **Schematic:** Contains the complete canvas data.

### Example Structure

```json
{
  "name": "...",
  "pageSizeType": 0,
  "createdAt": "...",
  "schematic": {
    "components": [
      {
        "id": "resistor",
        "designator": "R1",
        "value": "220R",
        "x": 120.0,
        "y": 80.0,
        "rotation": 90.0,
        "mirrorH": false,
        "mirrorV": false
      }
    ],
    "wires": [
      {
        "startComponentIndex": 0,
        "startPin": 1,
        "endComponentIndex": -1,
        "endX": 200.0,
        "endY": 80.0,
        "endJunctionWireIndex": 0
      }
    ]
  }
}
```

The `Core::Project` layer stores the `schematic` block as an opaque `QJsonObject`, without introducing a dependency on Qt Widgets.

The generation and interpretation of its internal structure are handled by `MainEditorWindow`, which belongs to the UI layer.

---

## Recent Bug Fixes — User Feedback

The following issues were identified and fixed during development based on user feedback.

### 1. Extra Lines in Logic Gate Symbols

- 🐛→✅ When dynamic input line rendering was introduced to match the actual number of gate inputs, two previously hardcoded lines were accidentally left in place.

  As a result:
  - NOT gates displayed three lines instead of one.
  - Other logic gates displayed four lines instead of the expected two or N lines.

  The redundant hardcoded lines were removed.

### 2. Junction Positions Not Updating When Host Wires Move

- 🐛→✅ Junction endpoints now store their relative positions along the host wire path, using the segment index and the fractional distance along that segment.

  When a host wire changes its route due to rotation or movement of a connected component, `DesignScene::notifyWireRouteChanged()` updates all dependent wires and their graphical junction positions.

  A recursion-depth guard has also been added to protect against potential circular dependencies.

### 3. Active Components List Was Empty After Reopening Projects

- 🐛→✅ `ActiveComponentsPanel::componentIds()` and `setComponentIds()` were introduced.

  The active components list is now included in project serialization and restoration.

### 4. Overview Panel Was Too Small

- 🐛→✅ The fixed height of 110 pixels was removed.

  The panel's Size Policy was changed to Expanding, allowing it to occupy the available space within its layout using the stretch factor.

### 5. Initial Zoom and Zoom In/Out Toolbar Buttons

- 🐛→✅ The primary issue was caused by the permanently enabled `AnchorUnderMouse` setting.

  When clicking toolbar zoom buttons, the cursor was no longer positioned over the canvas. Consequently, the view attempted to zoom around an invalid cursor position, causing unexpected content movement and making the buttons appear non-functional.

  The behavior was corrected:

  - The default anchor is now `AnchorViewCenter`.
  - `AnchorUnderMouse` is enabled temporarily only during mouse-wheel scrolling.
  - Initial zoom is now explicitly configured using:

    `DesignView::setZoomPercent(70.0)`

  This provides consistent and predictable initial zoom behavior.

---

## Project Status

ProteusClone is currently under active development.

The application already includes a functional schematic editor, component library, component manipulation, electrical wiring, project serialization, and behavioral models for selected digital components.

A complete circuit simulation engine, multi-pin component support, and runtime state persistence remain future development tasks.

---

<p align="center">
  <i>Engineering ideas into practical solutions.</i>
</p>
