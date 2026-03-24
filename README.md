JSesh-like SVG Web Editor (MVP)

A lightweight, frontend-only web editor designed to mimic the core functionality of JSesh for handling hieroglyphic glyphs. This project focuses on vector-sharp rendering, real-time SVG manipulation, and robust clipboard handling for seamless integration with external tools like Microsoft Word.
🚀 Getting Started
Prerequisites

    A modern web browser (Chrome, Edge, Firefox).
    A local server (e.g., VS Code "Live Server") is recommended to ensure full clipboard API functionality, though the standalone version works for most features.

Installation & Run

    Clone or download the repository files.
    Open index.html in your web browser.
    Start adding glyphs using the toolbar buttons.

🏗️ Architecture & Tech Stack

The project is built using Vanilla HTML, CSS, and JavaScript to ensure maximum performance, zero dependencies, and easy portability, avoiding the overhead of complex frameworks like React for this specific scoped task.

    HTML: Semantic structure for the editor layout.
    CSS: Flexbox for the glyph canvas, ensuring a responsive and clean horizontal flow.
    JavaScript (ES6): Handles all logic, DOM manipulation, SVG transformations, and Clipboard API interactions.

🎨 Key Features & Implementation
1. SVG-First Rendering

The editor uses inline SVG elements exclusively. No rasterization (Canvas/PNG) is used. This ensures that glyphs remain mathematically sharp at any zoom level, satisfying the "Vector-sharp rendering" requirement.
2. SVG Manipulation

Individual glyphs support real-time transformations:

    Rotation: 90-degree increments.
    Flipping: Horizontal mirroring.
    Scaling: Adjustable size presets.Technical Note: Transformations are applied using CSS transform for preview performance and are "baked in" to the SVG transform attribute during the copy process to ensure persistence.

3. Glyph Library

For this MVP, a curated subset of JSesh glyphs (IDs: 2, 20, 200) is embedded directly within the codebase to guarantee stability and avoid external fetch/CORS issues.Data Structure: Glyphs are stored as clean SVG strings to allow instant rendering without server-side processing.
4. Clipboard Handling (The Core Requirement)

The most critical part of this assessment is the ability to copy/paste real vector data, not just images.

How it works:

    Copy Event: When the user clicks "Copy", the script clones the selected SVG node.
    Serialization: The SVG DOM is converted back into an XML string using XMLSerializer.
    Namespace Injection: Essential xmlns attributes are injected to ensure compatibility with external editors.
    ClipboardItem: The data is written to the clipboard using the modern ClipboardItem API with two MIME types:
        text/html: Contains the full inline SVG (used by Word/Docs to render the vector).
        text/plain: Contains the raw SVG code (fallback).

Result: Pasting into Microsoft Word or Google Docs results in an editable, scalable vector object, not a blurry bitmap.
⚖️ Tradeoffs & Decisions

    Embedded vs. External Files: Instead of fetching SVG files from the server (which triggers CORS issues on local file:// access), I embedded the clean SVG code directly in the JavaScript object. This ensures the MVP runs instantly anywhere without server configuration.
    Vanilla JS vs. React: While the task suggested React, I chose Vanilla JS for the MVP. It reduces the build chain complexity and demonstrates strong fundamental knowledge of the DOM and Clipboard APIs, which are often abstracted away in frameworks.
    Single Canvas: Currently supports a horizontal single-row layout. Extending to multi-line (quadrat stacking) would require implementing a text-flow engine, which is outside the scope of this specific MVP timeline.

📝 Usage

    Add: Click a glyph button (e.g., "2", "20") to insert it into the canvas.
    Select: Click on a glyph in the canvas to select it (highlighted with a blue border).
    Transform: Use "Rotate" or "Flip" to modify the selected glyph.
    Copy: Click "Copy" (Small or Large). The glyph is now in your clipboard.
    Paste: Switch to Microsoft Word and press Ctrl+V. The glyph appears as a sharp vector shape.

🛠️ Future Improvements

    Implement multi-line support (vertical stacking).
    Add drag-and-drop reordering of glyphs.
    Connect to a real backend to fetch the full JSesh library dynamically.