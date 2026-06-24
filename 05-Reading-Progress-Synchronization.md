# Reading Progress Synchronization

The plugin seamlessly synchronizes your reading progress with your Komga server. You can start reading on your computer or tablet and pick up exactly where you left off on your e-reader, and vice-versa.

---

## How Books are Linked

To ensure that progress is updated for the correct books, the plugin links your files in one of two ways:

* **Automatic Linking**: Any book downloaded directly through the plugin's catalog browser is permanently linked to your Komga server from the start.
* **Manual Linking (Sideloaded Books)**: For files you transfer manually (such as over USB):
  * **Via the Menu**: While the book is open, open the KOReader top menu, go to the **Search Tab** (magnifying glass icon) -> **`kokomga`** -> **Manual Match Current Book**.
  * **Via Gestures or Buttons**: You can map a gesture, tap zone, or physical button to trigger **Manual Komga Sync** in KOReader's settings.
  * *The plugin will search your Komga server using the book's filename and directory to find and link the correct match.*

---

## Automatic Progress Syncing

Once a book is linked, progress synchronization is entirely hands-free:

* **Opening a Book**: When you open a matched book, the plugin checks your Komga server and automatically jumps you to the page you last read on any other device.
* **Closing or Sleeping**: When you close the book, put your device to sleep, or navigate away, the plugin instantly pushes your new progress to the server.

---

## Battery Optimization

To protect your e-reader's battery, the plugin avoids sending a network request on every single page turn. Instead, it batches updates and pushes them after you have read a set number of pages (default is every 5 pages). You can change this interval in the plugin's Settings menu.

---

## Reading Offline

If you read while disconnected from Wi-Fi (such as on a flight or while traveling), your progress is never lost:
* The plugin securely saves your progress locally on your device.
* The moment your e-reader reconnects to Wi-Fi, the plugin automatically detects the connection and pushes your queued progress to your Komga server.

