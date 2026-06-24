# Authentication & Server Setup

To access your Komga library directly on your KOReader device, you need to connect the plugin to your server. You can do this in one of two ways.

---

## 1. Standard Login (Recommended)

This is the easiest and most secure method. You can log in using your normal Komga credentials. 

### How to log in:
1. Open the KOReader top menu, go to the **Search Tab** (magnifying glass), and tap **`kokomga`** -> **Settings**.
2. Enter your **Server URL** (for example, `http://192.168.1.100:8080`).
3. Enter your **Username** (email address) and **Password**.
4. Tap **Connect**.

> 🔒 **Security Note**: Your password is never saved on your device. The plugin securely sends your credentials to the Komga server to request a unique "API Key" just for your device, and then discards your password from memory.

---

## 2. Manual API Key Setup

If you prefer not to enter your password on your e-reader, you can generate an API key from your computer and use it to log in.

### How to set up manually:
1. Log into your Komga server via your web browser.
2. Go to **Account Settings** (your avatar) -> **API Keys**.
3. Generate a new API Key (e.g., name it "KOReader").
4. On your KOReader device, open the **`kokomga` Settings**.
5. Enter your **Server URL** and paste the **API Key** you generated.
6. Tap **Connect**.

---

## Troubleshooting Connection Issues

* **Check Wi-Fi**: Ensure your KOReader device is connected to the same local network as your Komga server.
* **Verify Server Address**: Make sure to include the protocol (`http://` or `https://`) and the port number (e.g., `:8080`) in the Server URL.
* **Secure Connections (HTTPS)**: If your server uses a secure HTTPS connection, the plugin fully supports it out-of-the-box.

