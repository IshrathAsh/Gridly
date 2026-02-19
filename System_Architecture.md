# System Architecture

## 1. Data Schema
The entire site state is a single JSON object:
- `userProfile`: Name, bio, avatar URL.
- `layout`: An array of objects containing `i` (id), `x`, `y`, `w`, `h`.
- `widgets`: A dictionary where keys are widget IDs and values contain the widget type (social, text, image, etc.) and content.

## 2. Component Hierarchy
- `App.tsx`: Main entry point.
- `EditorCanvas.tsx`: The wrapper for `react-grid-layout`.
- `WidgetFactory.tsx`: A conditional renderer that returns the correct widget based on type.
- `Sidebar/`: Contains the "Widget Library" and "Property Editor."
- `Navbar/`: The pill-shaped floating bar for toggling "Edit/Preview" and "Export."

## 3. Storage Strategy
- **Persistence:** Save the state to `localStorage` on every change.
- **Portability:** A "Download Config" button exports the JSON state.
- **Import:** An "Upload Config" button allows users to restore their layout.