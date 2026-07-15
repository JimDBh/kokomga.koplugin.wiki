# Next Chapter Flow

To provide a seamless reading experience, the plugin handles transitions between books and chapters automatically, so you never have to interrupt your reading flow.

---

## 1. Background Pre-Downloading (Next N Chapters)

Instead of waiting until you reach the end of a book to download the next chapter, you can configure the plugin to download the next $N$ chapters sequentially in the background while you are reading.

* **Configuration**: Go to the **Search Tab** -> **`kokomga`** -> **Options** -> Tap **Pre-download next chapters** -> Enter a number (e.g. `2`). Enter `0` to disable background pre-downloading.
* **How it works**:
  * When you open a book, a background subprocess is spawned to check the next $N$ chapters on the Komga server.
  * If a chapter is already downloaded locally, it is skipped (the index advances to check the subsequent ones).
  * Any missing chapters within the window are pre-downloaded silently.
  * This process runs on a separate OS thread to ensure zero UI lag or freezing during reading.
  * Standby locks are handled automatically to ensure the device doesn't enter sleep mode mid-download.
  * If you switch chapters, the queue automatically cascade-triggers to fill the new pre-download window.

---

## 2. Moving to the Next Book or Chapter (End-of-Book Transitions)

When you turn the page past the very last page of a book or chapter, the plugin automatically checks your Komga server to see if there is another book in the series. 

Depending on whether that next book is already on your e-reader, here is what happens:

### A. The next book is already on your device (Downloaded)
* By default, a prompt appears asking if you want to **Open Next Chapter**.
* **Skip end-of-book prompt**: If you want to bypass this popup entirely, you can enable **Skip end-of-book prompt (directly open next book)** in the plugin options. When enabled, KOReader will immediately open the next book without any prompts!

### B. The next book is not yet on your device
* If you have an active Wi-Fi connection, a prompt will offer to **Download & Open** the next chapter.
* **Race Condition Protection**: If the next chapter is still actively downloading in the background when you reach the end of the book and click **Download & Open**, the plugin will detect it, display a message `"Finishing background download..."`, and poll it to open as soon as it completes (instead of initiating a duplicate download).

---

## 3. Auto-Marking Completed Books

If you have KOReader's **Auto mark completed on end of book** setting turned on:
* Reaching the end of a book will instantly mark it as 100% complete in your local library.
* The plugin will immediately sync this 100% completed status to your Komga server so all your devices stay in perfect alignment.
