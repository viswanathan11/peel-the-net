# 🧅 Peel the Net

**Explore the Tor Network — Node by Node, in Real Time**

**Peel the Net** is a real-time web platform that visualizes and documents every active Tor node with detailed public metadata. From entry guards to exit relays, Peel the Net helps you peel back the layers of the Tor network and explore its architecture in depth.

🌐 **Live Website**: [https://peelthenet.pratikpatil.me](https://peelthenet.pratikpatil.me)

---

## 📊 Features

Peel the Net provides up-to-date, structured, and visualized data about each Tor node, including:

- 🔐 **Fingerprint** & **Nickname**
- 🌐 **IP Address**, **OR Port**, **Dir Port**
- 🏳️ **Country** & **Geolocation**
- 🚩 **Flags**: Guard, Exit, Fast, Stable, Valid, etc.
- 📦 **Relay Type**: Guard, Exit, Middle, Bridge
- ⚡ **Advertised Bandwidth**
- 🕒 **Uptime**, **Last Seen**, **Published Timestamp**
- 🛠️ **Platform**, **Tor Version**
- 📬 **Contact Info**, **Family Fingerprints**

---

## 🕓 Public Dataset Updated Every 30 Minutes

We capture a fresh snapshot of the entire Tor relay network **every 30 minutes**.

You can download the latest datasets in:

- 📄 **JSON**
- 📊 **CSV**

📂 **Public Dataset**: [Dataset](/dataset)

Use this data in your own tools, scripts, or research pipelines.

---

## 📦 TorLens — Real-time Tor network monitoring and node data library for Node.js


**[TorLens](https://github.com/0xpratikpatil/torlens)** is our companion Node.js library built for developers who want direct access to Tor relay metadata in their own applications.

With TorLens, you can:

- 🔍 Query nodes by IP, fingerprint, or host
- 📥 Fetch live relay data
- 🛠 Integrate Tor network intelligence into custom tools, scripts, or dashboards
- 📚 Use as a backend module for monitoring or OSINT purposes

TorLens makes working with the Tor network programmatically easy, clean, and scalable.

---

## 📸 Screenshots

| Home View | 
|----------------|
| ![Home Screenshot](https://github.com/user-attachments/assets/152577a2-22ca-4139-bf92-3791e750ecc0) |

| Node Detail View | 
|----------------|
| ![Node Detail](https://github.com/user-attachments/assets/b92e36e1-0a9a-4177-b5e5-c4d7c774e038) |


---

## 📚 Use Cases

- Academic research on anonymity networks
- Real-time monitoring of Tor relay health
- OSINT and cybersecurity analysis
- Educational tools for learning Tor’s architecture

---

## 🛡 License

This project is licensed under the **MIT License**.  
Feel free to use, modify, and contribute — just preserve the original license and attribution.

See [`LICENSE`](./LICENSE) for details.

---

> Peel back the layers. Understand the network.  
> 🧅 [https://peelthenet.pratikpatil.me](https://peelthenet.pratikpatil.me)

---

## 🚀 Local Setup

Follow these steps to run Peel the Net locally on Windows (PowerShell). These instructions assume you have admin rights to install software.

- **Node.js & npm**: Install Node.js 18+ (Node 20 recommended). Download from https://nodejs.org/ and follow the installer.
- **Python** (optional — for dataset script): Install Python 3.10+ from https://www.python.org/ if you plan to run `cron/dataset.py`.

1. Open a PowerShell terminal and confirm versions:

```powershell
node --version
npm --version
python --version # optional, only if running dataset script
```

2. Install JavaScript dependencies:

```powershell
cd path\to\peel-the-net
npm install
```

3. Run the development server (Next.js):

```powershell
npm run dev
# Open http://localhost:3000 in your browser
```

4. Build and run production preview:

```powershell
npm run build
npm run start
```

5. Lint (optional):

```powershell
npm run lint
```

6. (Optional) Run the dataset script that fetches Tor relay snapshots and writes CSV/JSON into `dataset/`:

```powershell
cd cron
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python dataset.py
# Generated files will be placed in the repository `dataset/` directory
```

Notes:
- The web app uses the public Onionoo API (https://onionoo.torproject.org/) for real-time relay details — no API key required.
- If you have a preferred package manager, `pnpm` or `yarn` work too — adjust commands accordingly.
