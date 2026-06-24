# Quality of Life Features

Configuration settings for e-ink layouts, network optimization, and local image cache management.

---

## 1. Auto RTL for Komga books (`auto_rtl_direction`)

Automatically configures the reading order for books linked to your Komga server.

### How it works:
* On document open, if the book is linked to a book ID on your Komga server, the reading order is set to Right-to-Left (RTL):
  ```lua
  ui.view:onToggleReadingOrder(true)
  ```
* This preference is saved directly to the document's sidecar (`.sdr`) settings:
  ```lua
  ui.doc_settings:saveSetting("inverse_reading_order", true)
  ```

---

## 2. Cover Caching & "Clean Cache"

Cover thumbnails are cached inside `komga_covers/` in your KOReader data folder to reduce bandwidth and speed up list loading.

### Cache Validation:
The plugin uses the `lastModified` timestamp from Komga API responses to validate cached covers:
```lua
if self.plugin.settings.never_update_covers or cache.covers[cache_key] == lastModifiedString then
    return local_path -- Loads cached image instantly
end
```

### The "Clean Cache" Option:
Wipes all local cover metadata timestamps stored in settings (`self.plugin.settings.library_metadata_cache = {}`) and forces a full re-fetch of all covers from the server on next load.

---

## 3. Network & Performance Settings

* **Cache Covers** (`cache_covers`): Toggle downloaded covers entirely. If disabled, a fast text-only browser list is rendered.
* **Never Update Cached Covers** (`never_update_covers`): When checked, the plugin skips server timestamp validation and always loads the cached cover from local storage if available.
