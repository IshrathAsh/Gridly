# User Experience & Features

## 1. The Builder Mode
- Users can click a "+" button in the Nav to add a new widget.
- Widgets appear at the bottom of the grid.
- Users can drag widgets to reposition and use a handle to resize them.
- Clicking a widget opens a "Settings" modal or sidebar to edit its content.

## 2. Widget Types
- **Profile:** Image, Title, Subtitle.
- **Social Link:** Icon selection + URL.
- **Description:** Rich text/Markdown support.
- **Map:** Visual location pin.
- **Project:** Large image with a title overlay.

## 3. The Navigation Bar
- A floating pill at the bottom of the screen.
- Left side: "BentoBox" logo.
- Center: Toggle switch between "Edit" and "Preview."
- Right side: Export (JSON) and Theme toggle.

## 4. Responsive Behavior
- Desktop: 4-column layout.
- Tablet: 2-column layout.
- Mobile: 1-column layout (Stack).
- The `react-grid-layout` must handle these breakpoints smoothly.