# Interface Diagram Builder

A browser-based interactive tool for creating system interface diagrams. Build visual representations of system modules and their interfaces with an intuitive drag-and-drop interface.

## Features

- **Add Modules**: Create boxes representing system modules/components
- **Drag and Drop**: Move modules anywhere on the canvas
- **Connect Modules**: Draw interface connections between modules
- **Subsystem Organization**: Assign modules to subsystems for better organization
- **Dual Views**: Switch between visual diagram view and hierarchical table view
- **Label Everything**: Rename modules and connections with custom names
- **Export/Import**: Save your diagrams as JSON and load them later
- **Delete Items**: Remove modules and their connections easily

## How to Use

### Getting Started

1. Open `index.html` in any modern web browser
2. The canvas will be ready to start building your diagram

### Switching Views

The application provides two complementary views:

- **Diagram View** (default): Visual canvas for creating and arranging module boxes with connections
- **Table View**: Hierarchical view organizing modules by subsystem with interface details

Click **"Switch to Table View"** or **"Switch to Diagram View"** to toggle between views.

### Adding Modules

- Click the **"Add Module"** button in the toolbar (diagram view only)
- A new module box will appear on the canvas
- Click the edit button (pencil icon) when a module is selected to edit its properties

### Moving Modules

- Click and drag any module to reposition it
- Modules can be placed anywhere on the canvas

### Creating Connections

1. Click **"Connection Mode: OFF"** button to enable connection mode (it will change to "ON")
2. Click on a connection point (green dots) on the first module
3. Click on a connection point on the second module
4. A line with a label will be created between them
5. Double-click the connection label to edit the interface name

### Connection Points

Each module has 4 connection points:
- Top
- Bottom
- Left
- Right

### Assigning Subsystems

Organize your modules into subsystems for better structure:

1. Click on a module to select it
2. Click the **edit button** (pencil icon) that appears
3. Enter or select a subsystem name in the modal dialog
4. The subsystem name will appear below the module name
5. Subsystems are automatically suggested as you type based on existing ones

Modules without an assigned subsystem appear in the "Unassigned" group in table view.

### Editing Elements

- **Edit Module**: Click on a module to select it, then click the pencil icon to open the edit dialog
- **Rename Module**: Use the edit dialog or double-click the module name
- **Assign Subsystem**: Use the edit dialog to set or change the subsystem
- **Rename Connection**: Double-click the connection label
- **Delete Module**: Click on a module to select it, then click the × button that appears
- **Note**: Deleting a module also removes all its connections

### Saving and Loading

- **Export**: Click "Export JSON" to download your diagram as a JSON file
- **Import**: Click "Import JSON" to load a previously saved diagram

### Clearing the Canvas

- Click **"Clear All"** to remove all modules and connections
- You'll be asked to confirm before clearing

### Table View Features

The hierarchical table view provides a structured overview of your system:

- **Subsystem Grouping**: Modules are organized by their assigned subsystem
- **Collapsible Sections**: Click subsystem headers to expand/collapse sections
- **Interface Details**: See all incoming and outgoing interfaces for each module
  - **Green badges**: Incoming interfaces (from other modules)
  - **Orange badges**: Outgoing interfaces (to other modules)
- **Module Count**: Each subsystem header shows the number of modules it contains
- Hover over interface badges to see the interface type/label

## Tips

- Use descriptive names for modules to represent different system components (e.g., "Database", "API Server", "Frontend")
- Assign modules to subsystems to group related components (e.g., "Frontend", "Backend", "Data Layer")
- Label connections with interface types (e.g., "REST API", "WebSocket", "gRPC")
- Organize modules spatially to show system architecture layers in diagram view
- Use table view to review and verify all interfaces between modules
- Switch between views: diagram for visual design, table for comprehensive review
- Save your work regularly using the Export function
- The canvas auto-expands to accommodate your diagram
- Use the edit modal to quickly assign multiple modules to the same subsystem

## Technical Details

- Pure HTML, CSS, and JavaScript - no external dependencies
- Uses SVG for drawing connections in diagram view
- Dual view architecture: visual diagram and hierarchical table
- Modal-based editing for module properties
- Subsystem autocomplete using HTML5 datalist
- Responsive design works on different screen sizes
- Export format is JSON including subsystem assignments for easy integration with other tools

## Browser Support

Works in all modern browsers:
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
