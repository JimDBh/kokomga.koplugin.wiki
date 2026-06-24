# Reading Progress Synchronization

`kokomga` synchronizes reading progress with Komga by intercepting KOReader's native sync hooks, queuing updates when offline, and pushing updates at configured intervals.

---

## 1. How Books are Linked

To prevent network overhead and incorrect matches, book linking is explicit:

* **Automatic Linking on Download**: Any book downloaded via the `kokomga` catalog browser has its server Book ID saved to the document's sidecar (`.sdr`) settings as `komga_book_id` and cached globally in `matched_books_cache`.
* **Manual Match**: For books transferred manually (e.g., via USB):
  * **Option A (Menu)**: Open the book, open the KOReader top menu -> **Search tab** -> **`kokomga`** -> **Manual Match Current Book**.
  * **Option B (Dispatcher / Gesture)**: Trigger the KOReader Dispatcher action **Manual Komga Sync** (`komga_sync_now`), which can be mapped to gestures, keys, or selected in the Dispatcher action list.
  * *Both options query Komga using the current filename and parent directory name to establish the link.*
* **No Background Guessing**: If a book has not been downloaded via the browser or manually matched, the plugin remains inactive for that document.

---

## 2. KOReader `kosync` Interception

If KOReader's native progress synchronization plugin (`kosync`) is enabled, `kokomga` intercepts its calls to integrate seamlessly:

* **`getProgress` Hook**: On document open, the plugin intercepts `kosync:getProgress`. If online and matched, it pulls reading state from Komga.
* **`updateProgress` Hook**: On suspend, page-marking, or closing, it intercepts `kosync:updateProgress` and pushes progress to Komga.
* **Chained Fallback**: If offline, unmatched, or on network failure, execution falls back immediately to KOReader's native `kosync` handler.

---

## 3. Intervals & Offline Caching

* **Page Interval Sync**: Progress updates are choked by page intervals to optimize battery:
  * Updates are pushed only every `sync_interval_pages` pages read (default: 5).
* **Offline Cache**: If progress cannot be sent (offline):
  * The local state is marked **dirty**.
  * A connection listener (`onNetworkConnected`) automatically pushes queued progress once Wi-Fi is restored.
