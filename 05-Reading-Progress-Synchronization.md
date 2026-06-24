# Reading Progress Synchronization

The plugin seamlessly synchronizes your reading progress with your Komga server by integrating directly with KOReader's native progress synchronization (**`kosync`**) plugin.

---

## Automatic Progress Syncing

Once a book is linked, the plugin hooks into `kosync` to automatically pull your latest reading progress from the Komga server when you open a book, and send your updated progress back to the server when you close or suspend it. It also sends progress updates periodically every few pages while reading, depending on your configured interval.

---

## How Books are Linked

To ensure that progress is updated for the correct books, the plugin links your files in one of two ways:

* **Automatic Linking**: Any book downloaded directly through the plugin's catalog browser is permanently linked to your Komga server from the start.
* **Manual Linking (Sideloaded Books)**: For files you transfer manually (such as over USB):
  * **Via the Menu**: While the book is open, open the KOReader top menu, go to the **Search Tab** (magnifying glass icon) -> **`kokomga`** -> **Manual Match Current Book**.
  * **Via Gestures or Buttons**: You can map a gesture, tap zone, or physical button to trigger **Manual Komga Sync** in KOReader's settings.
  * *The plugin will search your Komga server using the book's filename and directory to find and link the correct match.*


