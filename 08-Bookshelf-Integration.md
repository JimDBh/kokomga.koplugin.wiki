# Bookshelf Integration

If you use the [Bookshelf](https://github.com/AndyHazz/bookshelf.koplugin) home screen plugin, `kokomga` can add Komga as a shelf source, so your Komga library appears as a regular Bookshelf shelf.

Requires Bookshelf to be installed and `kokomga` to be connected to your server.

---

## 1. Adding a Komga Shelf

Choose one list for each shelf:

* **All Series** (default) — your whole Komga library, with Komga's sorting and filters (see below).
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

## 2. Sorting and Filtering

Long-press a Komga shelf to edit it. In place of Bookshelf's own sort and filter options, the editor shows Komga's:

* **Komga:** changes which list the shelf shows.
* **Show:** filters by read status — Unread, In Progress, Completed. Tick any combination, then **Apply**. Every list has it.
* **All Series** has two more:
  * **Sort:** title (A–Z or Z–A), recently added, recently updated, recently read, release date, or book count.
  * **Filter:** read status, library, and publication status (ongoing, ended, hiatus, abandoned). Each takes any combination.

Ticking nothing, or everything, shows everything. Sorting and filtering for All Series are done by Komga, so the shelf still pages through your whole library.

A series or collection opened from a filtered shelf keeps its read-status filter.

---

## 3. Browsing and Downloading

* **Series** appear as folders. Tap one to see all of its books inside Bookshelf.
* **Collections** appear as folders too. Tap one to see its series, then a series to see its books.
* **Series badges**: with Bookshelf's folder count badge turned on, each series shows **unread / total**.
* **Read state**: a fully read series is marked finished, like a finished book. With Bookshelf's **Fade finished books** on, both fade.
* **Books** show their Komga cover, read progress, and a tick once they are downloaded. Their summary appears in the card at the top of the screen — or the series' summary, when a chapter has none of its own.
* **Books not downloaded yet**: the first tap previews the book at the top of the screen. Tap it again, or long-press it, to open its details with a **Download & Open** button. The download goes through `kokomga`, so the book is linked to Komga for progress sync and the next-chapter flow.
* **Downloaded books** open like any other book on your device.

---

## 4. What a Komga Shelf Shows

* Only book details and covers are fetched; nothing is downloaded until you ask.
* **All Series** is fetched from Komga a page at a time as you browse, so even a large library opens quickly.
* The other lists are cached and refreshed from Komga after the cache expiry time set in `kokomga`. Covers are fetched a page at a time, as you browse.
* **Pull down** on a Komga shelf to refresh it from Komga straight away.
* When the device is offline, the shelf shows what it has cached.
* Komga shelves always display as covers.

---

## 5. Compatibility

Bookshelf has no official way for other plugins to add a shelf source, so this integration hooks into Bookshelf's internals. It was built against Bookshelf v5.1.5. If a future Bookshelf update changes those internals, Komga shelves may stop appearing, but the rest of Bookshelf keeps working.
