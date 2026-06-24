# Downloads & Bulk Actions

Automated file downloading, organization, folder covers, and metadata populating.

---

## Download Destination & Directory Structure

1. **Base Directory**: Defaults to the KOReader **Home Directory**. Can be overridden via Settings -> **Custom Download Directory**.
2. **Series Subfolders**: If `download_to_subfolder` is enabled (default: true), downloads are grouped under their series name:
   ```text
   Download Directory/
   └── [Series Title]/
       ├── Book 1.cbz
       └── Book 2.cbz
   ```
3. **Naming & Formats**: Invalid filesystem characters are stripped (`/ \ : * ? " < > |`). Extensions are mapped dynamically from server MIME-types (e.g. EPUB, PDF, CBZ, CBR).

---

## Series Folder Cover Images

To enable series-level cover art in KOReader's local folder view (e.g., CoverBrowser plugin):
* When a book is downloaded, the plugin checks if a cover image (e.g., `.cover.jpg` or `.cover.png`) already exists in the series subfolder.
* If missing, it fetches the series thumbnail from `/api/v1/series/{id}/thumbnail` and saves it as a hidden file (e.g., `.cover.jpg`).

---

## Automated Metadata Injection

Upon successful download, book metadata is written to KOReader's local sidecar (`.sdr`) settings:
* **Title & Description**
* **Series Title & Index (Volume/Number)**
* **Authors (Writers, Pencillers, Editors, etc.)**

KOReader will parse and display this metadata instantly without needing to extract embedded tags from the file.

---

## Bulk Downloads

Long-press a book in the browser catalog to access bulk actions:

1. **Download Selected**: Downloads manually checked books.
2. **Download Remaining**:
   * Computes the index boundaries of the current page:
     ```lua
     local start_idx = math.max(1, (page_num - 1) * p.page_size + 1)
     local end_idx = math.min(#self.item_table, page_num * p.page_size)
     ```
   * Identifies and skips books already fully downloaded to prevent duplicates.
   * Downloads all remaining books on that page in the background.
