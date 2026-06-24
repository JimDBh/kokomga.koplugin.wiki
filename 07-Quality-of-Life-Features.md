# Quality of Life Features

Additional tools and configurations to streamline your reading experience and integrate side-loaded books.

---

## 1. Auto RTL (Right-to-Left) Direction

The plugin automatically configures the reading order to Right-to-Left (RTL) for manga and books linked to your Komga server. 

### What you see and do:
* **Automatic Detection**: When you open any book that has been matched with your Komga library, the reading direction is instantly adjusted to RTL for comfortable manga reading.
* **Persistent Setting**: This preference is automatically saved to the document's local settings folder (`.sdr`), so your reading flow is never interrupted.

---

## 2. Side-Loaded Book Matching

If you already have books manually copied (side-loaded) to your e-reader, you can link them directly to their corresponding entries on your Komga server.

### What you see and do:
* **Manual Matching**: Simply use the "Match Current Book" action in the menu. This opens a search screen pre-populated with the file name to find the book on your Komga server.
* **Persistent Link**: Once matched, the plugin writes the unique Komga Book ID and series metadata directly to a `custom_metadata.lua` file inside your document's `.sdr` directory.
* **Instant Fallback**: In future sessions or if the local cache is cleared, the plugin automatically reads this local sidecar file to immediately resolve the book's identity on your Komga server without requiring a new server search.

