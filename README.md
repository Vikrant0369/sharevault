# ShareVault

**ShareVault** is a browser-based **Peer-to-Peer (P2P) file-sharing Web Application** hosted live via **GitHub Pages** at `https://vikrant0369.github.io/sharevault/`. It enables users to transfer files directly between devices—such as a smartphone and a laptop, or between two people located far apart—using a **6-letter code** or a **QR code**, without uploading or storing actual file data on a central server or cloud database.

---

## Table of Contents

1. [Why ShareVault Was Built & What Problem It Solves](#why-sharevault-was-built--what-problem-it-solves)
2. [Key Benefits, Plus Points & Real-World Use Cases](#key-benefits-plus-points--real-world-use-cases)
3. [How P2P Transfer Works Without Saving Files on a Server](#how-p2p-transfer-works-without-saving-files-on-a-server)
4. [Tech Stack & Exact Role of Every Technology](#tech-stack--exact-role-of-every-technology)
5. [Key Features & User Controls](#key-features--user-controls)
6. [End-to-End System Flowchart](#end-to-end-system-flowchart)
7. [Step-by-Step Lifecycle (One-to-One Walkthrough)](#step-by-step-lifecycle-one-to-one-walkthrough)
8. [Planned Future Upgrades](#planned-future-upgrades)
9. [Screenshots & Visual Documentation](#screenshots--visual-documentation)
10. [Running Locally & Hosting on GitHub Pages](#running-locally--hosting-on-github-pages)
11. [Project Scope, AI Assistance & Practical Ownership](#project-scope-ai-assistance--practical-ownership)

---

## Why ShareVault Was Built & What Problem It Solves

While general file-sharing ideas exist on the web, everyday file transfer still creates friction in real life:

- **Phone-to-Laptop Transfer Hassle:** Moving files between a phone and a laptop often requires cables, driver/connection setup, or jumping through extra apps.
- **Requesting Files From Someone Far Away:** When someone is located far away and needs to send a document, media file, or project file, chat platforms like WhatsApp or other intermediaries can feel inconvenient, restricted, or prone to unwanted compression/quality loss depending on how files are sent.
- **Unwanted Third-Party Server Storage:** Uploading personal files or important documents to an intermediate server means trusting external storage and waiting through separate upload and download stages.
- **Accidental Page Reloads & Manual Multi-File Downloads:** Refreshing a browser tab during transfer can interrupt an active session, and downloading multiple files one by one takes extra clicks.
- **Complex Interfaces for Beginners:** Many technical tools look intimidating to someone using them for the first time.

**ShareVault** was created out of these practical problems to offer a **simple, beginner-friendly, direct browser-to-browser transfer flow** where files move in chunks directly between peers without server-side file storage, preserving quality and keeping the interface easy to use.

---

## Key Benefits, Plus Points & Real-World Use Cases

- **Easy Phone-to-Laptop & Cross-Device Sharing:** Open ShareVault in a browser and transfer files between a phone and a laptop using a 6-letter code or QR code without needing cables.
- **Requesting Files From Anywhere (Even Far Away):** Even if the other person is far away, they can open the web app, connect via code or QR, and send documents or files directly without complicated setup.
- **Lossless Transfer (No Quality Compromise):** JavaScript slices files into `ArrayBuffer` chunks for transfer over the WebRTC data channel and reassembles those exact chunks into a `Blob` on the receiver side for browser download—avoiding quality loss or re-encoding.
- **Direct & Reliable Data Movement:** Transfers move straight between connected browsers via chunks with buffer/flow control (`bufferedAmount` / `bufferSize`) and manual GB limits, helping data move cleanly without server-side file retention.
- **Beginner-Friendly Interface:** Designed with clear screens, straightforward actions, and **Light**, **Dark**, and **Night** themes so even a first-time or beginner user can navigate it easily.
- **No Native App Installation Needed:** Runs directly in a web browser on supported devices and is hosted free on **GitHub Pages** (`https://vikrant0369.github.io/sharevault/`).

---

## How P2P Transfer Works Without Saving Files on a Server

- **Connection / Signaling vs. File Data:** PeerJS helps establish the peer connection and peer IDs (paired with the 6-letter code or QR code) so two browsers can connect directly. The actual file content is **not** stored on a file server or database.
- **Chunking (`ArrayBuffer` slices):** On the sender side, JavaScript slices the file into smaller `ArrayBuffer` chunks and sends them over the WebRTC data channel while monitoring buffer flow (`bufferedAmount` / `bufferSize`).
- **Browser Reconstruction (`Blob` + `<a download>`):** On the receiver side, JavaScript collects the incoming chunks, constructs a `Blob` in memory, creates a temporary URL via `URL.createObjectURL(blob)`, triggers a download through an `<a download>` element into the browser's `Downloads` folder (avoiding `showSaveFilePicker` folder-access errors), and revokes the temporary URL afterward. History stores only lightweight metadata (such as file name, size, and timestamp) in `localStorage`—not the file itself.

---

## Tech Stack & Exact Role of Every Technology

- **HTML:** Structures the web pages/views (Home, Send, Receive, History), buttons, inputs (GB limit, code, PIN/expiry), progress indicators, and QR containers.
- **CSS:** Handles page layout, responsive styling, custom theme variables (`Light`, `Dark`, `Night`), pull-to-refresh guard (`overscroll-behavior-y: contain`), and visual/SVG animations.
- **JavaScript:** Manages app logic, theme persistence, manual GB limit checks, session expiry/PIN/one-time options, `ArrayBuffer` chunk slicing, flow control, `Blob` reconstruction, `<a download>` triggers, **Total File Count** & **Download All**, **Circular Progress Ring** updates, **Completed** states, `beforeunload` reload protection, and History tracking.
- **PeerJS (WebRTC DataChannel):** Enables direct peer-to-peer browser-to-browser data channels and peer connections.
- **QRCode.js:** Generates a QR code on the sender side for fast device pairing.
- **html5-qrcode:** Scans QR codes via camera on the receiver side to connect quickly.
- **Browser `localStorage`:** Persists user theme preference (`Light`, `Dark`, `Night`) and transfer History metadata (not file payloads).
- **GitHub Pages:** Hosts the static web application from the repository over HTTPS at `https://vikrant0369.github.io/sharevault/`.

---

## Key Features & User Controls

- **Direct P2P Transfer:** Sends file chunks directly from sender to receiver over a WebRTC DataChannel with no server file storage.
- **6-Letter Code & QR Code Pairing:** Connect by typing a 6-letter code or scanning the QR code with a camera.
- **Manual GB Size Limit:** Set a manual GB limit before transfer so oversized files do not overload memory or stall a session.
- **Session Expiry / Timer & Optional Controls:** Configure session expiry/timer so sessions expire after a set duration, along with optional controls such as PIN or one-time behavior where enabled.
- **Total File Count & Single-Click "Download All":** Displays total file count and size on the receiver screen with a **Download All** button to download files cleanly.
- **Circular Progress Ring (`Indigo–Cyan`), `%` & `Completed` State:** Shows a download icon (`↓`), animates a circular SVG progress ring with percentage during transfer, and switches to a **Completed** badge when done.
- **Reload & Pull-to-Refresh Protection:** Warns via `beforeunload` when attempting to reload during an active transfer and uses `overscroll-behavior-y: contain` to help prevent accidental mobile pull-to-refresh reloads.
- **Three Theme Modes (`Light`, `Dark`, `Night`):** Switch themes anytime and keep the choice saved in `localStorage`.
- **History Tracking:** Review and clear sent and received transfer records (metadata saved in `localStorage`).

---

## End-to-End System Flowchart

```mermaid
flowchart TD
    A["Open ShareVault on GitHub Pages"] --> B["Load UI and Theme from localStorage"]
    B --> C{"Send or Receive?"}

    C -->|"Send"| D["Select files and set GB limit / timer / PIN"]
    D --> E{"Within GB limit?"}
    E -->|"No"| F["Block and show limit alert"]
    E -->|"Yes"| G["Generate 6-letter code via PeerJS and QR via QRCode.js"]
    G --> H["Wait for receiver before expiry"]

    C -->|"Receive"| I["Enter code or scan QR via html5-qrcode"]
    I --> J["Connect via PeerJS"]

    H --> K["Direct WebRTC DataChannel (No server file storage)"]
    J --> K
    K --> L["JavaScript slices file into ArrayBuffer chunks and checks buffer"]
    L --> M["Send chunks and update circular ring % and progress"]
    M --> N{"More chunks left?"}
    N -->|"Yes"| L
    N -->|"No"| O["Receiver JavaScript rebuilds Blob, triggers download and marks Completed"]
    O --> P["Save metadata (name, size, time) to localStorage History"]
