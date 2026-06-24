# Next Chapter Flow

## How It Works

When reaching the final page of a document and attempting a page turn, KOReader triggers `onEndOfBook`. `kokomga` intercepts this event and runs the following sequence:

1. **Check for Next Book**: The plugin queries Komga's next book endpoint:
   ```text
   GET /api/v1/books/{id}/next
   ```
2. **Evaluate Local Availability**:
   * **If the next book is downloaded locally**: A prompt asks if you want to **Open Next Chapter**. If accepted, KOReader loads the next file instantly.
   * **If the next book is NOT downloaded**: A prompt offers to **Download & Open** the next chapter. If accepted, the file is fetched in the background, metadata is injected into its sidecar (`.sdr`), and the document is opened immediately.
3. **Handle Series Completion**: If no subsequent book exists, standard KOReader end-of-document behavior takes over.

---

## Auto-Marking Completed

If KOReader's native setting **Auto mark completed on end of book** (`end_document_auto_mark`) is active:
* The local document summary status is marked as `"complete"`.
* The plugin instantly pushes a 100% reading progress update to the Komga server.
