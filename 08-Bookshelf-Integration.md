# Bookshelf Integration

If you use the [Bookshelf](https://github.com/AndyHazz/bookshelf.koplugin) home screen plugin, `kokomga` can add Komga as a shelf source, so your Komga library appears as a regular Bookshelf shelf.

Requires Bookshelf to be installed and `kokomga` to be connected to your server.

---

## 1. Adding a Komga Shelf

Choose one list for each shelf:

* **Keep Reading** — books you're partway through, most recently read first.
* **On Deck** — the next unread book in each series you're reading.
* **Recently Read Series**
* **Recently Added Series**
* **Recently Added Books**
* **One-Shots** — every one-shot, by title.
* **Collections** — your Komga collections.

There are two ways to add one, and both create the same shelf:

* **From Bookshelf**: create or edit a shelf, tap **Source**, then choose **Komga…** and a list.
* **From kokomga**: open the KOReader menu, go to the **Search Tab** (magnifying glass icon) -> **`kokomga`** -> **Options** -> **Add Komga Shelf to Bookshelf**, and choose a list.

You can add several Komga shelves, one per list. Rename, move, set an icon on, or delete them in Bookshelf like any other shelf.

---

## 2. Browsing and Downloading

* **Series** appear as folders. Tap one to see all of its books inside Bookshelf.
* **Collections** appear as folders too. Tap one to see its series, then a series to see its books.
* **Books** show their Komga cover, with a tick once they are downloaded.
* **Books not downloaded yet**: the first tap previews the book at the top of the screen. Tap it again, or long-press it, to open its details with a **Download & Open** button. The download goes through `kokomga`, so the book is linked to Komga for progress sync and the next-chapter flow.
* **Downloaded books** open like any other book on your device.

---

## 3. What a Komga Shelf Shows

* Only book details and covers are fetched; nothing is downloaded until you ask.
* Lists are cached and refreshed from Komga after the cache expiry time set in `kokomga`. Covers are fetched a page at a time, as you browse.
* **Pull down** on a Komga shelf to refresh it from Komga straight away.
* When the device is offline, the shelf shows its cached list.
* Komga shelves keep Komga's order and always display as covers. The shelf editor has no sort or filter options for them; in their place, the **Komga:** button changes which list the shelf shows.

---

## 4. Compatibility

Bookshelf has no official way for other plugins to add a shelf source, so this integration hooks into Bookshelf's internals. It was built against Bookshelf v5.1.5. If a future Bookshelf update changes those internals, Komga shelves may stop appearing, but the rest of Bookshelf keeps working.
