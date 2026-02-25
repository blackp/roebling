# Project Spec: "The Bridge"
**Secure Copy/Paste & Stay-Alive Tunnel**

## 1. Architecture & Security Model
The system uses a "Server-Primary" model where the Mac hosts the logic and the Windows machine acts as a restricted client.

* **Tunneling:** [Tailscale Funnel](https://tailscale.com/kb/1223/funnel/) provides the HTTPS URL, ensuring traffic is encrypted and routed to your specific Mac node.
* **The Gatekeeper:** The backend enforces a **Single Client Policy**. If one browser session is active, all other connection attempts are rejected with a `403 Forbidden`.
* **Master Switch:** An `APP_LIVE` boolean on the Mac controls the flow. If `OFF`, the Windows client is forcibly disconnected and its Wake Lock is released.

---

## 2. Backend Component (Mac / FastAPI)
The backend manages the state and interacts with the Mac hardware (Clipboard and Notifications).

### Core Logic:
* **State Management:** * `is_active`: Boolean (controlled by Mac-only UI).
    * `current_client`: Stores the session ID of the connected Windows machine.
* **Clipboard Sync:** Uses `pyperclip` to inject strings directly into the macOS clipboard.
* **Notification Relay:** Uses `osascript` to trigger native macOS alerts when the Windows client sends a "ping" signal.
* **Endpoints:**
    * `GET /`: Serves the Windows UI.
    * `POST /toggle`: (Localhost only) Flips the `is_active` state.
    * `WS /connect`: The WebSocket tunnel for text and Wake Lock signals.

---

## 3. Frontend Component (Windows Browser)
A lightweight JS application that runs in a standard browser (Chrome/Edge).

### Features:
* **Text Tunnel:** A `textarea` that broadcasts its contents to the Mac via WebSocket on change.
* **Screen Wake Lock:** * On successful connection: Requests `navigator.wakeLock.request('screen')`.
    * On disconnection or "Kill Signal": Calls `wakeLock.release()`.
* **Visual Feedback:** The background color changes based on state:
    * **Green:** Connected & Awake.
    * **Red:** Master Switch is OFF (Sleep allowed).
    * **Yellow:** Connection Lost / Reconnecting.
* **Privacy Alert:** A "Check Windows" button that sends a generic signal to the Mac without sending screen or notification content.

---

## 4. Coding Agent Instructions
*Use the following prompt to initialize the code generation:*

> "Build a FastAPI web app for a Mac-to-Windows bridge. 
> 1. **State:** Maintain a global `APP_LIVE` state. Provide a local `/admin` page to toggle this.
> 2. **WS Logic:** Implement a WebSocket `/ws` that only accepts one connection at a time. If `APP_LIVE` becomes False, send a 'SHUTDOWN' message to the WS and close it.
> 3. **Clipboard:** When text is received via WS, use `pyperclip.copy()` on the Mac.
> 4. **Wake Lock:** The HTML frontend must use the JavaScript Wake Lock API when connected. If it receives 'SHUTDOWN', it must release the lock immediately to allow the Windows machine to sleep.
> 5. **Security:** Require a simple header token (e.g., `X-Bridge-Token`) for the Windows client to connect, which matches a token defined on the Mac."
