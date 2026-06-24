# Authentication & Server Setup

Configure the connection to your Komga server using either **Auto-Generate API Key** or **Manual Setup**.

---

## 1. Auto-Generate API Key (Recommended)

Temporary credentials are exchanged for a dedicated server API key. Passwords are never persisted on the device.

### API Flow:
1. Credentials are base64-encoded to form a `Basic` authentication header:
   ```lua
   self.auth_header = "Basic " .. encode_base64(username .. ":" .. password)
   ```
2. The plugin issues a `POST` request to `/api/v2/users/me/api-keys` with payload `{ comment = "KOReader Client" }`.
3. The returned API Key and server URL are persisted in `kokomga.lua`. Username and password are deleted from memory.

---

## 2. Manual Setup

1. In the Komga Web UI, navigate to **Account Settings** -> **API Keys** and generate a key.
2. In the `kokomga` Settings Menu, input:
   * **Server URL**: Server path (e.g., `http://192.168.1.100:8080`).
   * **API Key**: The generated token.

### Authentication Headers
All API requests utilize the custom `X-API-Key` header or basic fallback:
```lua
function KomgaAPI:get_headers()
    local headers = {
        ["Accept"] = "application/json",
        ["Content-Type"] = "application/json"
    }
    if self.api_key and self.api_key ~= "" then
        headers["X-API-Key"] = self.api_key
    elseif self.auth_header then
        headers["Authorization"] = self.auth_header
    end
    return headers
end
```

---

## Technical Notes

* **Settings Storage**: Configuration is stored in KOReader's settings directory as `kokomga.lua`.
* **SSL/HTTPS**: Fully supported using KOReader's native `ssl.https` module.
