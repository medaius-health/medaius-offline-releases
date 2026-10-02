# Medaius Offline

Record patients anywhere, even without internet. Sync to Medaius for AI, analytics and more.

Medaius Offline is a free clinic app. It keeps patients, visits, notes, forms and photos on one clinic computer. It works with no internet at all. When the internet comes back, it sends the records to your Medaius account.

**[⬇ Download the latest version](../../releases/latest)**

---

## 1. Download

Open [the latest release](../../releases/latest) and pick the file for your computer:

| Your computer | Download this file |
|---|---|
| Windows 10 or 11 | `Medaius-Offline-Setup-<version>.exe` |
| Mac with Apple chip (M1, M2, M3, M4…) | `Medaius-Offline-<version>-arm64.dmg` |
| Mac with Intel chip | `Medaius-Offline-<version>.dmg` |
| Linux | `Medaius-Offline-<version>.AppImage` |

Not sure which Mac you have? Apple menu  → **About This Mac**. "Chip: Apple M…" means Apple chip. "Processor: Intel" means Intel.

You can ignore the other files (`.zip`, `.yml`, `.blockmap`). The app uses them for updates.

## 2. Install

### Windows
1. Double-click the `.exe` file.
2. Windows may show **"Windows protected your PC"**. Click **More info**, then **Run anyway**.
3. The app installs and opens.

### Mac
1. Double-click the `.dmg` file.
2. Drag **Medaius Offline** into **Applications**.
3. Open it from Applications. The first time, macOS says it cannot check the app. Click **Done** (not "Move to Trash").
4. Open **System Settings → Privacy & Security**. Scroll down and click **Open Anyway** next to Medaius Offline. Enter your Mac password.
5. The app opens. You only do this once.

### Linux
1. Right-click the `.AppImage` file → **Properties → Permissions** → tick **Allow executing as program**. Or in a terminal: `chmod +x Medaius-Offline-*.AppImage`
2. Double-click it to start.
3. On Ubuntu 22.04 or newer, if nothing happens, install FUSE once: `sudo apt install libfuse2`

> The Windows and Mac warnings appear because the app is not yet signed with a paid certificate. The app is safe; only download it from this page.

## 3. First start

The app asks for:
1. **Clinic name**
2. **Your name, username and password**. This is the first admin account.

Click **Create clinic**. That's it.

> **Keep the admin password safe.** It cannot be reset by email. Write it down and store it in a safe place, or create a second admin account.

Then, in **Settings**, add the phone number, logo and staff accounts (**Settings → Users → Add user**). Each person logs in with their own account.

## 4. Use it on phones and tablets (optional)

One computer holds the data. Other phones, tablets and computers on the **same Wi-Fi** can use it in a browser. Nothing to install on them.

1. On the main computer: **Settings → Network sharing** → switch it on.
2. It shows an address (like `http://192.168.1.20:8787`) and a QR code.
3. On the phone or tablet, scan the QR code or type the address. Log in with your own account.

The main computer must stay on while others use it. Ask your IT person to give it a **fixed IP address**, so the address does not change.

## 5. Keep your data safe

- The app saves a **backup every day** by itself (the last 7 days).
- **Once a week**, copy the data to a USB drive: **Settings → Backups → Back up to a folder or USB…**. Keep the USB drive outside the clinic.
- If the computer is lost or broken, a USB backup is how you get the records back.

## 6. Send records to Medaius

You need a Medaius account (an admin in your organization).

**With internet:**
1. Open **Cloud sync** on the main computer.
2. Click **Connect to the cloud**. Your browser opens Medaius. Sign in and approve.
3. Back in the app, check the organization and confirm.
4. Click **Sync**. Do this whenever there is internet.

**No internet at the clinic?** Send a file instead:
1. **Cloud sync** → set an **Export passcode** (4 to 12 digits).
2. Click **Export .zip**. Copy the file to a USB drive.
3. On any computer with internet, double-click the `.zip` and type the passcode to open it.
4. Sign in to Medaius → **Admin → Data Import**. Import the files in number order: `1-patients.csv`, `2-encounters.csv`, `3-notes.csv`, `4-documents.csv`. The `README.txt` inside the file explains each step.
5. Back in the app, click **Confirm imported**. Then delete the `.zip` and the opened folder: they hold patient data.

## 7. Updates

- **Windows and Linux:** when a new version is out, an **Update** button appears at the top. Click it, then **Restart to update**. Your data is backed up first and stays as it is.
- **Mac:** for now, updates do not install by themselves. Download the new `.dmg` from this page and drag it into Applications again. Your data stays as it is.

To check by hand: **Settings → About & updates → Check for updates**.

## Privacy

Your records stay on your clinic computer. They leave only when you sync or export them to your own Medaius account.

The app sends a small, anonymous usage report once a day (for example: app version, language, number of patients as a range). It never sends names, notes or any patient details. You can see the exact message in **Settings → Privacy**.

## Help

Email **support@medaius.com**. Tell us the app version (**Settings → About & updates**) and what you see on screen.

---

Free to use. Closed source. See [LICENSE](LICENSE). Made by [Medaius](https://medaius.com).
