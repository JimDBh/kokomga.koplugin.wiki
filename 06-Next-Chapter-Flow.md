# Next Chapter Flow

To provide a seamless reading experience, the plugin handles transitions between books and chapters automatically, so you never have to interrupt your reading flow.

---

## 1. Background Pre-Downloading (Next N Chapters)

Instead of waiting until you reach the end of a book to download the next chapter, you can configure the plugin to download the next $N$ chapters sequentially in the background while you are reading.

* **Configuration**: Go to the **Search Tab** -> **`kokomga`** -> **Downloads & Storage** -> Tap **Pre-download next chapters** -> Enter a number (e.g. `2`). Enter `0` to disable background pre-downloading.
* **How it works**:
  * When you open a book, a background subprocess is spawned to check the next $N$ chapters on the Komga server.
  * If a chapter is already downloaded locally, it is skipped (the index advances to check the subsequent ones).
  * Any missing chapters within the window are pre-downloaded silently (including automatic AVIF/unsupported image conversion when needed, with no popup interrupting your reading).
  * This process runs on a separate OS thread to ensure zero UI lag or freezing during reading.
  * Standby locks are handled automatically to ensure the device doesn't enter sleep mode mid-download.
  * If you switch chapters, the queue automatically cascade-triggers to fill the new pre-download window.

---

## 2. Removing Finished Chapters (Keep the Last N)

To keep your device from filling up, the plugin can remove chapters you've finished as you read on.

* **Configuration**: Go to the **Search Tab** -> **`kokomga`** -> **Downloads & Storage** -> Tap **Remove finished chapters** -> Enter a number (e.g. `3`). Enter `0` to keep everything (the default).
* **How it works**:
  * When you move on to the next chapter, the plugin keeps the last $N$ chapters of that series, counting the one you just opened, and removes older ones.
  * For example, with `3`, moving from chapter 4 to chapter 5 keeps chapters 3, 4 and 5 and removes chapter 2 and earlier.
  * Only chapters marked finished — on Komga, or in KOReader — are removed. A chapter you skipped or left partway through is kept.
  * Only the book file is removed. Its KOReader data (reading position, highlights, and notes) is kept.
  * It happens quietly in the background, without interrupting the chapter you're reading, and works offline too.

---

## 3. Moving to the Next Book or Chapter (End-of-Book Transitions)

When you turn the page past the very last page of a book or chapter, the plugin looks up the next book in the series.

* **Remembered next books**: While you read, the plugin remembers which book comes next. At the end of a book it uses that, so the next chapter opens straight away — without asking your Komga server, and even when you're offline.
* If the next book isn't known yet, the plugin asks your Komga server, which needs a connection.

Depending on whether that next book is already on your e-reader, here is what happens:

### A. The next book is already on your device (Downloaded)
* By default, a prompt appears asking if you want to **Open Next Chapter**. This works offline too.
* **Skip end-of-book prompt**: If you want to bypass this popup entirely, you can enable **Skip end-of-book prompt (directly open next book)** under **Sync & Reading**. When enabled, KOReader will immediately open the next book without any prompts!

### B. The next book is not yet on your device
* If you have an active Wi-Fi connection, a prompt will offer to **Download & Open** the next chapter.
* **Race Condition Protection**: If the next chapter is still actively downloading in the background when you reach the end of the book and click **Download & Open**, the plugin will detect it, display a persistent `"Finishing background download..."` notice, and poll it to open as soon as it completes (instead of initiating a duplicate download).

---

## 4. Auto-Marking Completed Books

If you have KOReader's **Auto mark completed on end of book** setting turned on:
* Reaching the end of a book will instantly mark it as 100% complete in your local library.
* The plugin will immediately sync this 100% completed status to your Komga server so all your devices stay in perfect alignment.
