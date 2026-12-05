# 📄 GIMP 3.2 / 3.0 AI Assistant Plugin 1.5

**GIMP AI ASSISTANT**  
Official Download & Guide (Global)

**Download 1.5:** https://github.com/D-DChannel/GIMP-AI-Assistant/releases/tag/v1.5  
Download `GIMP-AI-Assistant-1.5-setup.exe` (about 455 MB). You need about 700 MB of free disk space.

Compatible with GIMP 3.2 / 3.0 on Windows.

**What's new in 1.5:** AI cutout now returns with a layer mask, so you can paint back what was cut too much. New **AI Blend Erase** removes a selected area by blending it with its surroundings. Installation is now a one-file installer — no manual plug-in copying.

---

## ✨ Features & Highlights

* **AI Auto Background Removal**: State-of-the-art AI automatically isolates subjects (people or products) with incredible precision. **New in 1.5: the result comes back with a layer mask.** If the AI cut too much, paint white on the mask to bring it back; paint black to hide more.
* **AI Blend Erase**: Select an unwanted object — a little larger than the object itself — and the AI blends the area with the surrounding texture. The result returns on a separate layer, so your original stays untouched. The classic brush-style erase is still available as a backup.
* **Landscape Sharpness Enhancement**: Crisp and vibrant enhancement tailored specifically for scenery and landscape photos.
* **Portrait Sharpness Enhancement**: Enhances clarity and skin detail for portraits.
* **Auto White Balance**: Automatically eliminates color casts to restore original, true-to-life colors and clean whites.
* **Black & White**: Instantly convert any image into a high-quality monochrome photo.
* **E-Commerce & ID Photo AI Auto-Crop**: Simply set your desired image size and margins. The AI detects the subject and crops it perfectly — ideal for online marketplace listings and official ID photos!
* **Automated Batch Processing**: Combine features like *Crop + Resize + Enhancement* for bulk workflows. Put your images in the `AI_Input` folder, and let the AI process many photos automatically. Note: batch cutouts are saved as transparent images without a layer mask. To fix a cutout afterwards, redo that one photo with the single-photo AI cutout.

---

## ⚡ Quick Start

1. Download `GIMP-AI-Assistant-1.5-setup.exe` from the link above and double-click it. Click **Next**. A `GIMP_AI` folder and a desktop shortcut are created, and the plug-ins are placed into GIMP 3.2 / 3.0 automatically. No manual copying is needed.
2. Double-click the desktop shortcut **GIMP AIアシスタント 1.5** (or `main.exe` inside the `GIMP_AI` folder). A black window opens — **keep it open while you use the assistant**. Closing it stops the local server.
3. Open GIMP and start the Script-Fu server: **Filters** → **Development** → **Script-Fu** → **Start Server**. Make sure the port is `10008`, then click **OK**.
4. Open the operation panel in your browser:  
   https://createkidslab.com/ai-assistant1_5/  
   The panel does not open automatically.

That's it! Enjoy your powered-up editing workflow in GIMP.

---

## ⚠️ Important Notices (Please Read First)

* **Old versions are not required**: Version 1.5 works on its own. You do not need 1.3 installed.
* **Keep the black window open**: The black window is the local Python server. If you close it, the operation panel will show the Japanese message **「python サーバーが起動してないようです」** ("The Python server does not seem to be running").
* **Security Software Warnings**: When launching the installer or `main.exe`, Windows Defender or your antivirus software may display a warning. Click **"More info"** and select **"Run anyway"** if you trust the file.
* **GIMP Connection Setup (Required every session)**: Each time you open GIMP, start the Script-Fu server again: **Filters** → **Development** → **Script-Fu** → **Start Server**, port `10008`.
* **If you install GIMP after the assistant**, run the setup file once more and the plug-ins will be placed automatically.

---

## 🛠️ Installation & Setup

### 1️⃣ Run the Installer (First Time Only)

Download `GIMP-AI-Assistant-1.5-setup.exe` from the Releases page and double-click it. Follow the installer. A `GIMP_AI` folder appears on your Desktop, and the plug-ins are installed automatically.

### 2️⃣ Directory Structure

> ⚠️ **Do not move or rename files** within the installed folder structure.

```text
Desktop\GIMP_AI/
├─ AI_Input/        <- Place raw images here
├─ AI_Output/       <- Processed files save here automatically
├─ main.exe         <- The local AI server program
├─ models/
├─ audio/           <- Store lip-sync voice clips here
├─ _internal/
└─ unins000.exe     <- Uninstaller
```

### 3️⃣ How to Use

1. Launch the desktop shortcut **GIMP AIアシスタント 1.5** and keep the black window open.
2. Launch GIMP and start the Script-Fu server (**Filters** → **Development** → **Script-Fu** → **Start Server**, port `10008`).
3. Open the operation panel in your browser: https://createkidslab.com/ai-assistant1_5/
4. Place your target images into the `AI_Input` folder when a feature asks for input files.
5. Click the buttons on the web interface to start AI background removal, erase, enhancement, or batch processing. Results appear in GIMP and/or are saved to the `AI_Output` folder.

---

### 4️⃣ Troubleshooting & Important Notes

* **「python サーバーが起動してないようです」**: The local server program is not running. Launch the desktop shortcut again and keep the black window open. If the black window does not appear, your antivirus software may be blocking it.
* **Error: "AI_Input is empty"**: Make sure you have placed valid image files (`.jpg` or `.png`) inside the `AI_Input` folder.
* **No response when clicking buttons**: Verify that the black window is still open and that you started the Script-Fu server in GIMP (**Filters → Development → Script-Fu → Start Server**).
* **AI Blend Erase**: Use it with **one photo open at a time** in GIMP.
* **Batch cutouts have no layer mask**: Batch cutouts are saved as transparent images. To fix one afterwards, redo that photo with the single-photo AI cutout.
* **File extensions are not shown**: If files such as `main` appear without `.exe`, that is a normal Windows display setting. The files themselves are fine.
* **System Load**: Heavy AI computation may temporarily spike CPU/GPU usage, but performance will return to normal as soon as processing finishes.

---

## 📄 Japanese Guide / 日本語の使い方

Full Japanese guide with the 1.5 installer steps:  
https://createkidslab.com/2026/12/01/ai-assistant1_5_howto/

Video (Japanese): https://youtu.be/zQJyjSyag9o

---

## ⚖️ Disclaimer & License

Please use, download, and install this software at your own risk. The developer assumes no responsibility for any damages, losses, or issues arising from the use of this tool.  
Redistribution of downloaded files, as well as modification, transfer, re-licensing, or sale of the source code (including secondary use), is strictly prohibited.

**Copyright © D&D Channel. All Rights Reserved.**
