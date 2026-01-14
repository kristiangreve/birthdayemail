# Interface Diagram Builder

A browser-based interactive tool for creating system interface diagrams. Build visual representations of system modules and their interfaces with an intuitive drag-and-drop interface.

## Features

- **Add Modules**: Create boxes representing system modules/components
- **Drag and Drop**: Move modules anywhere on the canvas
- **Connect Modules**: Draw interface connections between modules
- **Label Everything**: Rename modules and connections with custom names
- **Export/Import**: Save your diagrams as JSON and load them later
- **Delete Items**: Remove modules and their connections easily

## How to Use

### Getting Started

1. Open `index.html` in any modern web browser
2. The canvas will be ready to start building your diagram

### Adding Modules

- Click the **"Add Module"** button in the toolbar
- A new module box will appear on the canvas
- Double-click the module name to rename it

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

### Editing Elements

- **Rename Module**: Double-click the module name
- **Rename Connection**: Double-click the connection label
- **Delete Module**: Click on a module to select it, then click the × button that appears
- **Note**: Deleting a module also removes all its connections

### Saving and Loading

- **Export**: Click "Export JSON" to download your diagram as a JSON file
- **Import**: Click "Import JSON" to load a previously saved diagram

### Clearing the Canvas

- Click **"Clear All"** to remove all modules and connections
- You'll be asked to confirm before clearing

## Tips

- Use descriptive names for modules to represent different system components (e.g., "Database", "API Server", "Frontend")
- Label connections with interface types (e.g., "REST API", "WebSocket", "gRPC")
- Organize modules spatially to show system architecture layers
- Save your work regularly using the Export function
- The canvas auto-expands to accommodate your diagram

## Technical Details

- Pure HTML, CSS, and JavaScript - no external dependencies
- Uses SVG for drawing connections
- Responsive design works on different screen sizes
- Export format is JSON for easy integration with other tools

## Browser Support

Works in all modern browsers:
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
