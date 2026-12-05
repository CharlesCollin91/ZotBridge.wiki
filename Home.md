# How ZotBridge works

ZotBridge runs in the background on your computer, with an icon next to the clock. Its window is a page in your browser: closing the page does not stop ZotBridge. Here is every step of the setup, in order, then the Status page you use afterwards.

Get ZotBridge: [Download for Windows](https://github.com/CharlesCollin91/ZotBridge/releases/latest/download/ZotBridge-Setup.exe) · [Back to the project page](https://github.com/CharlesCollin91/ZotBridge)

---

## Step 1 · Choose

Pick where your Zotero files will be kept. **A. Online** sends them to a free cloud (Koofr, InfiniCLOUD or your own WebDAV server), **B. Local** keeps them on this computer, at home only or everywhere with Tailscale, and **C. Coming soon** explains why OneDrive, Google Drive and Dropbox are not ready yet. Select an option to see its setup time, advantages and limits, then continue with it.

![Step 1: choose where your Zotero files go](https://github.com/CharlesCollin91/ZotBridge/raw/main/docs/screenshots/1-choose.png)

## Step 2 · Safety check

Before anything changes, four steps make sure no PDF can be lost: sync your other devices, download every PDF on this computer, back up the Zotero data folder, and know that group libraries stay on Zotero Storage. Only your attached files need care; references, notes and annotations always stay safe on zotero.org. The next step opens once every box is ticked.

![Step 2: the safety check](https://github.com/CharlesCollin91/ZotBridge/raw/main/docs/screenshots/2-safety-check.png)

## Step 3 · Folder

Choose the folder where ZotBridge keeps your files, like Zotero Storage does on its servers. Type it, or click the folder button to pick it in Windows. When you click **Save and test**, ZotBridge writes, reads and deletes a test file to make sure the folder works. (With Koofr or InfiniCLOUD, this step guides you through creating your free account and app password instead.)

![Step 3: choose the folder](https://github.com/CharlesCollin91/ZotBridge/raw/main/docs/screenshots/3-folder.png)

## Step 4 · This computer

Tell Zotero to use ZotBridge instead of Zotero Storage: copy the address, username and password into Zotero's settings, click **Verify Server**, then sync. The count of files grows as Zotero uploads them, and **Recent activity** lists each PDF by name. Tick the box once Zotero has finished uploading.

![Step 4: connect Zotero on this computer](https://github.com/CharlesCollin91/ZotBridge/raw/main/docs/screenshots/4-this-computer.png)

## Step 5 · Other devices

Give your tablet, phone and other computers the same settings, so no device stays on Zotero Storage. With *This computer, everywhere*, the page walks you through Tailscale, which lets your devices reach your computer from anywhere, securely. The **Final test**: add a PDF on this computer and open it on your phone or tablet.

![Step 5: your other devices](https://github.com/CharlesCollin91/ZotBridge/raw/main/docs/screenshots/5-other-devices.png)

## Step 6 · Finish

Everything works, so you can turn off your Zotero Storage renewal. Keep ZotBridge running on this computer, which must stay on: the **Keep ZotBridge running** switch starts it with Windows.

![Step 6: finish](https://github.com/CharlesCollin91/ZotBridge/raw/main/docs/screenshots/6-finish.png)

## Status

Everything at a glance, any time: the sync method used, whether ZotBridge runs, the folder and its free space, the Zotero settings for your devices, and the latest uploads and downloads. Open it by double-clicking the icon next to the clock, or with the **Status** link at the top of the page.

![The Status page](https://github.com/CharlesCollin91/ZotBridge/raw/main/docs/screenshots/7-status.png)

## The icon next to the clock

Right-click it for **Status**, **Open ZotBridge**, **Run on start** (start with Windows) and **Quit ZotBridge**. If you don't see it, click the small **^** arrow next to the clock; you can drag the icon onto the taskbar to keep it visible.

