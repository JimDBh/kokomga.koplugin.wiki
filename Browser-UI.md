# Browser & Catalog User Interface

The plugin features an E-Ink optimized catalog browser mapped onto KOReader's native widget system.

---

## Accessing the Browser

1. Open the KOReader top menu -> **Search Tab** (magnifying glass icon).
2. Tap **`kokomga`** -> **Komga Browser**.
3. Main entry points:
   * **Libraries**: Browse by server libraries.
   * **Recently Added**: New books/series indexed by Komga.
   * **On Deck**: Next unread books in active series.

---

## Layout Modes

Toggle layout via the top-left menu icon:

### 1. List View
* Shows title, series, server reading progress, and a thumbnail cover.
* Rows separated by thin lines (`COLOR_GRAY`) scaling with DPI.
* Page size configured via `list_rows` (default: 5).

### 2. Grid View
* Grid of covers with text labels at the bottom of each cell.
* Page size computed dynamically: `grid_columns` × `grid_rows` (default: 3 × 3 = 9).

---

## Visual Overlays & Indicators

Renders directly onto book/series covers:

1. **Local Download Status (`↓`)**: Overlay indicating file is stored locally on the device.
2. **Reading Status**:
   * **`New`**: Progress is at 0%.
   * **`Done`**: Progress is at 100%.
   * **Page Tracker** (e.g., `45 / 120` or `Page 50`): Current progress on the server.

---

## Filtering and Pagination

* **Read Status Filter**: Filter catalogs by *Show All*, *Show Unread*, *Show In Progress*, or *Show Read*.
* **Pagination**: Bottom action buttons (Previous / Next) use dynamic capacity checking:
  ```lua
  local page_size = self:getPageSize(args.cover_type ~= nil)
  ```
