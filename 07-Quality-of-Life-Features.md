# Quality of Life Features

Additional features to streamline your reading experience.

---

## 1. Auto RTL (Right-to-Left) Direction

The plugin automatically configures the reading order to Right-to-Left (RTL) for manga and books linked to your Komga server. 

* **Automatic Detection**: When you open any book that has been matched with your Komga library, the reading direction is adjusted to RTL for comfortable manga reading.
* **Customizable**: You can enable or disable this automatic behavior at any time: open the KOReader menu, go to the **Search Tab** (magnifying glass icon) -> **`kokomga`** -> **Sync & Reading** -> toggle **Auto RTL for Komga books**.

---

## 2. Only List Writers as Authors

For comics with large creative teams (pencillers, inkers, colorists, letterers, etc.), you can limit author metadata to writers only:

* Go to **`kokomga` → Display & Appearance → Only list writers as authors**.
* When enabled, a book's author list comes from Komga's `writer` role only (falling back to all authors if a book has no credited writer). Applies to downloaded metadata, the browser list view, and Bookshelf.

---

## 3. Side-Loaded Book Matching

If you already have books manually copied (side-loaded) to your e-reader, you can link them directly to their corresponding entries on your Komga server.

* **Manual Matching**: Simply use the "Manual Match Current Book" action in the menu. This opens a search screen pre-populated with the file name to find the book on your Komga server.

---

## 4. KOReader Dispatcher Actions & Gestures

The plugin registers global KOReader Dispatcher actions. This allows you to bind these shortcuts to swipe gestures, corner taps, keyboard hotkeys, or profiles:

* **Browse Komga library (`komga_browse`)**: Launches the native Komga browser directly from either the File Manager or inside a book.
* **Manual Komga Sync (`komga_sync_now`)**: Triggers a manual sync process for the currently open matched book.

To set up gestures for these actions:
1. In KOReader, open the top menu and navigate to **Settings** (gear icon) -> **Device** -> **Gestures**.
2. Select the zone/type of gesture you want to configure (e.g. *Multiswipe* or *Tap corners*).
3. Find and select the action from the list.
