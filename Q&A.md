# Q&A

## ❓ Q. The app frequently disconnects or fails to fetch status

|home|servers|settings|
|---|---|---|
|<img height="512" alt="Screenshot_1752314770" src="https://github.com/user-attachments/assets/aedc0ec6-b421-4bf0-9bf4-25d1c0e6fd5c" />|<img height="512" alt="Screenshot_1752314921" src="https://github.com/user-attachments/assets/f3d57369-2cd6-40ea-b500-c2e4e69eab28" />|<img  height="512" alt="Screenshot_1752314992" src="https://github.com/user-attachments/assets/ac0995bb-49d4-45fb-96dd-67ed9cafc210" />|

### 💡 Answer

On certain devices, the app may occasionally fail to connect to your Pi-hole
server during automatic refresh.
This can happen when the refresh timing aligns poorly with how long the server
keeps connections open.

### 🛠 Temporary Workaround

**Try adjusting the auto-refresh interval in the app settings.**

Using exact round numbers like **"5 seconds" (5000 ms)** may increase the chance
of connection issues.
Shifting the interval slightly **up or down** can help avoid this.

#### ❌ Avoid

* 5 seconds (5000 ms)

#### ✅ Recommended

* 4 seconds (4000 ms)
* 6 seconds (6000 ms)

> Since version 1.4.0, the app automatically adds a small buffer to avoid this
> issue, but manual adjustment may still help in some cases.

### 🔧 Optional Tip

If you continue to experience this issue, feel free to
[open an issue](https://github.com/tsutsu3/pi-hole-client/issues).
We're working to improve the reliability across all environments.
