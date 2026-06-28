# KodeKE
v1.0 (Currently)
A lightweight, powerful, and offline-capable Integrated Development Environment (IDE) built entirely with web technologies. Designed for rapid prototyping, seamless media handling, and AI-assisted coding.

Note: This IDE runs entirely in your browser. Your files and data are safely stored locally on your device.
Core Features

1. Workspace & Editor
   
   Multi-Tab Interface: Open and manage
   multiple files simultaneously.

   Live Preview: Real-time rendering of
   your HTML, CSS, and JS code.

   Flexible Layout: Adjustable split panels
   with drag-to-resize functionality.
   
   Supports 3 rotation modes (Vertical,
   Horizontal, Reversed).
   
   Line Numbers & Sync Scroll: Custom-built
   line numbering that syncs perfectly with
   your scrolling.

3. File & Media Management
   
   Advanced Local Storage: Uses IndexedDB
   to safely store unlimited text code and
   heavy binary files.

   Modern Web Format Support: Full
   rendering support for images, fonts, and
   videos including .webp, .mp4, .woff2,
   .ico, and .svg.

   Drag & Drop Import: Easily impor
   texternal files by dragging them
   directly into the editor.

   File Export: Download your code and
   media files instantly.

5. Smart Tab Interactions
   
   Double-Click to Rename: Easily rename
   your files inline.
   
   Drag-and-Drop Workspace: Click and drag
   any tab to smoothly reorder files and
   organize your workspace. File
   duplication is now safely handled via
   dedicated button to prevent accidental
   triggers.

7. AI Assistant (Gemini Integration)
   
   Inline Code Generation: Type @gemini
   [your prompt] and press Enter to summon
   the AI.

   Smart Indentation: Automatically matches
   the surrounding code's indentation when
   inserting generated code.

   Anti-Race Condition: The editor
   intelligently locks and visually dims
   while the AI is processing to prevent
   accidental data loss.

   Customizable Endpoint: Easily switch the
   API base URL to connect to Local AI
   Managers (e.g., LM Studio) for offline
   AI processing.

9. Performance & Security
    
   Smart Blob Caching: The compiler only
   updates the Blob URLs for files that
   have been modified, drastically reducing
   lag when typing in large projects.

   Iframe Sandboxing: The live preview is
   sandboxed to prevent malicious scripts
   from breaking the main IDE interface.

   Non-Intrusive Notifications: Uses custom
   Toast notifications instead of blocking
   browser alerts for errors and success
   messages.
