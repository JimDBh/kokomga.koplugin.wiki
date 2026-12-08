# Downloads & Bulk Actions

The plugin offers fully automated downloading and file management, keeping your books perfectly organized and populated with complete details.

---

## Where Books are Saved

By default, the plugin downloads files directly to your KOReader **Home Directory**. All download folder options live under **`kokomga` → Downloads & Storage**:

* **Custom Download Dir**: Change the base download folder to any path on your device.
* **Separate Libraries into Subfolders** *(off by default)*: Groups downloads into a subfolder named after their Komga library (e.g., `Download Directory/Manga/...`). Combines cleanly with series subfolders when both are enabled.
* **Download into Series Subfolders** *(on by default)*: Groups books into subfolders named after their series (e.g., `Download Directory/My Manga Series/Book 1.cbz`). Toggle this off if you prefer all books saved directly in the base folder.

---

## AVIF & Unsupported Comic Image Conversion

KOReader cannot natively render certain modern image formats inside comic archives (`CBZ`/`CBR`), such as **AVIF**, **JPEG XL (`JXL`)**, or **HEIF/HEIC**.

`kokomga` handles these automatically during download using Komga's server-side page conversion API:

* **Automatic Detection**: Before downloading a comic archive, the plugin inspects its page list on Komga.
  * If all pages are formats KOReader already supports (JPEG, PNG, WebP, GIF, etc.), the book takes the fast direct `/file` download path with zero overhead.
  * If any page uses an unsupported format (`AVIF`, `JXL`, `HEIF`/`HEIC`), the plugin downloads the pages via Komga—requesting `?convert=jpeg` or `?convert=png` only for the unsupported pages—and packs them locally into an uncompressed (`.cbz`) archive.
* **Clear Foreground Progress Notice**: When conversion is needed during a foreground download, a notice is displayed (`Converting ... This may take longer than usual.`) and stays visible until conversion and saving finish. Background pre-downloads convert silently without interrupting your reading.
* **Configuration**: Go to **`kokomga` → Downloads & Storage → Convert unsupported images (AVIF)** to cycle between **`JPEG`** *(default)*, **`PNG`**, and **`Off`**.
* **Requirements & Notes**:
  * Your Komga user must have the **`PAGE_STREAMING`** role enabled (on by default for Komga users).
  * Your Komga server host must support decoding AVIF/JXL/HEIF (included out of the box in Komga's Docker `amd64`/`arm64`, macOS, and Windows builds; not available on 32-bit `arm` Docker or bare JAR installs without native libraries).
  * Applies to image-based comic archives (`CBZ`/`CBR`). PDFs and reflowable EPUBs are always downloaded as-is.

---

## Automatic Folder Cover Art

To support file browser plugins (like CoverBrowser) in displaying folder covers, the plugin automatically fetches folder artwork:
* When you download a book, if the series folder does not have a cover image, the plugin fetches the series thumbnail from your Komga server and saves it into the folder.

---

## Instant Book Details (Metadata)

When a book is downloaded, the plugin automatically pre-populates its metadata. This includes:
* **Book Title & Summary**
* **Series Name & Index (Volume or Chapter Number)**
* **Authors & Artists** *(optionally limited to writers only via **Display & Appearance → Only list writers as authors**)*

Because this information is saved directly with the book, KOReader displays full book details instantly without you having to manually configure or extract tags.

---

## Bulk Page Downloads & Actions

To save time, you can act on multiple books at once directly from the catalog browser:

1. **Check/Select Books**: Tap the cover image of multiple books in the browser to select them (a checkmark overlay will appear).
2. **Access the Bulk Menu**: Hold down (long-press) any book cover to bring up the actions list.
3. **Choose an Action**:
   * **Download Selected**: Downloads only the books you manually checked (skipping any already downloaded).
   * **Download Remaining on This Page**: Downloads all remaining books on the current page that aren't already on your device.
   * **Mark Selected as Read / Unread**: Bulk-updates read status for all selected books on Komga, local `.sdr` sidecars, and Bookshelf.



