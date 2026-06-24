# Authentication & Server Setup

To access your Komga library directly on your KOReader device, you need to connect the plugin to your server. You can do this in one of two ways.

---

## 1. Standard Login / Auto-Generate API Key (Recommended)

This is the easiest and most secure method. You can log in using your normal Komga credentials, and the plugin will securely exchange them for a dedicated server API key. 

### How to log in:
1. Tap the top of your screen to open the KOReader menu, go to the **Search Tab** (magnifying glass icon), and tap **`kokomga`**.
2. Tap **Server Setup** -> **Auto-Generate API Key**.
3. Enter your **Server URL** (for example, `http://192.168.1.100:8080`), your **Username/Email**, and your **Password**.
4. Tap **Generate**.

> 🔒 **Security Note**: Your password is never saved on your device. The plugin securely sends your credentials to the Komga server to request a unique "API Key" just for your device, and then discards your password from memory.

---

## 2. Manual Setup

If you prefer not to enter your password on your e-reader, you can generate an API key from your computer and save it manually on your device.

### How to set up manually:
1. Log into your Komga server via your web browser.
2. Go to **Account Settings** (your avatar) -> **API Keys**.
3. Generate a new API Key (e.g., name it "KOReader").
4. On your KOReader device, tap the top of your screen to open the menu, go to the **Search Tab** (magnifying glass icon), and tap **`kokomga`**.
5. Tap **Server Setup**:
   * Tap **Server URL**, enter your server's address, and tap **Save**.
   * Tap **API Key**, enter the generated key, and tap **Save**.

---

## Troubleshooting Connection Issues

* **Check Wi-Fi**: Ensure your KOReader device is connected to the same local network as your Komga server.
* **Verify Server Address**: Make sure to include the protocol (`http://` or `https://`) and the port number (e.g., `:8080`) in the Server URL.
* **Secure Connections (HTTPS)**: If your server uses a secure HTTPS connection, the plugin fully supports it out-of-the-box.

