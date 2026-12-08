# Bookshelf Integration

If you use the [Bookshelf](https://github.com/AndyHazz/bookshelf.koplugin) home screen plugin, `kokomga` can add Komga as a shelf source, so your Komga library appears as a regular Bookshelf shelf.

Requires Bookshelf v5.4.0 or later, and `kokomga` connected to your server.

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

To add one, create or edit a shelf in Bookshelf, tap **Source / grouping**, then choose **Komga** and a list.

You can add several Komga shelves, one per list. Rename, move, hide, or delete them in Bookshelf like any other shelf. A Komga shelf can also sit inside one of Bookshelf's **Shelf of shelves**.

---

## 2. Sorting and Filtering

Long-press a Komga shelf to edit it. Bookshelf shows **Server order** in place of its own sort options, leaves out its Filters row, and adds Komga's options:

* **Komga:** changes which list the shelf shows.
* **All Series** has:
  * **Sort:** title (A–Z or Z–A), recently added, recently updated, recently read, release date, or book count.
  * **Filter:** read status (Unread, In Progress, Completed), library, and publication status (ongoing, ended, hiatus, abandoned). Each takes any combination; tick values, then **Apply**.
* **Every other list** has **Show:**, which filters by read status — Unread, In Progress, Completed. Tick any combination, then **Apply**.

Ticking nothing, or everything, shows everything. Sorting and filtering for All Series are done by Komga, so the shelf still pages through your whole library. To make a shelf for one library, choose **All Series**, tick that library under **Filter → Library**, and rename the shelf after it.

A series or collection opened from a filtered shelf keeps its read-status filter.

---

## 3. Browsing and Downloading

* **Series** appear as folders, with their Komga cover in the shelf's folder style. Tap one to see all of its books inside Bookshelf. The first time you open one, it loads with its covers behind a short **Loading from Komga…** notice.
* **Collections** appear as folders too. Tap one to see its series, then a series to see its books.
* **Series badges**: they follow Bookshelf's folder badge settings, like a folder on your device. With badges on, each series shows its book count; with the "finished of total" format, books read out of the total (e.g. **8/12**).
* **Read state**: a fully read series is marked finished, like a finished book. With Bookshelf's **Fade finished books** on, both fade.
* **Books** show their Komga cover, read progress, and a tick once they are downloaded. Their summary appears in the card at the top of the screen — or the series' summary, when a chapter has none of its own.
* **Books not downloaded yet**: the first tap previews the book at the top of the screen. Tap it again, or long-press it, to open its details with a **Download & Open** button. The download goes through `kokomga`, so the book is linked to Komga for progress sync, automatic AVIF conversion when needed, and the next-chapter flow.
* **Downloaded books** open like any other book on your device.
* **Marking as Read / Unread**:
  * **Books**: long-press any Komga book to open its details dialog and tap **Mark as Read** or **Mark as Unread**.
  * **Series**: long-press any Komga series folder tile (in Covers or List view) to open the series or choose **Mark Series as Read** / **Mark Series as Unread**.
  * Read-status changes update your Komga server, local KOReader `.sdr` sidecars (for downloaded books), and Bookshelf's cached badges and counts immediately.

---

## 4. What a Komga Shelf Shows

* Only book details and covers are fetched; nothing is downloaded until you ask.
* **All Series** is fetched from Komga a page at a time as you browse, so even a large library opens quickly.
* The other lists are cached and refreshed from Komga after the cache expiry time set in `kokomga`. Covers are fetched a page at a time, as you browse.
* **Pull down** on a Komga shelf to refresh it from Komga straight away.
* When the device is offline, the shelf shows what it has cached.
* Komga shelves can use any of Bookshelf's views except Spines.

---

## 5. Compatibility

Komga joins Bookshelf through Bookshelf's shelf source API, added in Bookshelf v5.4.0, so Komga shelves keep working across Bookshelf updates. With an older Bookshelf, Komga shelves don't appear; update Bookshelf to get them. (`kokomga` 3.0.0 hooked into Bookshelf's internals instead, and was built against Bookshelf v5.1.5.)

If `kokomga` is disabled or not connected to a server, a Komga shelf shows empty, and fills again once `kokomga` is back.
