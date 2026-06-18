# 🎛️ grandMA3 onPC: Free LTC to MTC Routing Guide

![grandMA3](https://img.shields.io/badge/grandMA3-onPC-black?style=for-the-badge&logo=ma)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white)

## 📌 The Problem
By default, grandMA3 onPC only natively accepts **LTC (Linear Timecode)** via the dedicated physical port on a physical MA Command Wing. 

I designed this workaround for a multimedia installation running entirely on a PC and an MA Node. This guide provides a **completely free** method to input LTC into grandMA3 onPC by translating the incoming audio LTC signal into MTC (MIDI Timecode).

## 🛠️ What You Will Need
* **grandMA3 onPC** (Outputting via MA Node, though the output method is up to you)
* **An Audio Interface** (To receive the incoming LTC audio signal)
* **[Reaper](https://www.reaper.fm/)** (Audio workstation used for timecode translation)
* **[loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html)** by Tobias Erichsen (To route the MIDI signal internally on Windows)

---

## Step-by-Step Guide (Windows)

### Phase 1: Set up the Virtual MIDI Cable
grandMA3 uses MTC (MIDI Timecode), so we need a virtual MIDI cable to send the translated signal from Reaper to grandMA3.

1. Download and install **[loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html)**.
2. Open the application.
3. Click the **`+`** button at the bottom left to create a new MIDI loopback port (leave it named `loopMIDI Port` or name it `MA3 Timecode`).

### Phase 2: Translate LTC to MTC in Reaper
Reaper will listen to the incoming audio LTC and generate MTC in real-time.

1. Download, install, and open **Reaper**. Connect your audio interface to your PC.
2. **Set up the Audio Device:** 
   * Click the device text in the top right corner (or go to `Options > Preferences > Device`).
   * Select your Audio Interface and ensure your inputs are enabled.
3. **Set up MIDI Devices:**
   * Still in Preferences, go to `Audio > MIDI Devices`.
   * Find your newly created **loopMIDI Port** under *MIDI Outputs*, right-click it, and select **Enable output**. Apply and close preferences.
4. **Sync Reaper to incoming LTC:**
   * Right-click the project values/transport bar (where the BPM/Time is displayed) in the main window.
   * Select **External Timecode Synchronization > Synchronization options**.
   * Check **Enable synchronization to timecode**.
   * Select **Use input** and choose the specific audio interface channel your LTC is plugged into.
   * Ensure the **LTC Framerate** matches the framerate of the LTC you are receiving.
5. **Generate MTC:**
   * Go to the top menu bar and click `Insert > SMPTE LTC/MTC Timecode Generator`. 
   * A new media item will appear on a track. Drag the right edge of this item to extend it so it covers the entire duration of your show.
   * Right-click this newly created timecode item and go to `Source properties`.
   * Check the box for **Send MIDI (MTC)**. *(Note: I recommend to choose the same framerate as your original timecode here).*
6. **Route MTC to loopMIDI:**
   * On the track control panel (left side), click the **Route** button.
   * Under **MIDI Hardware Output**, select your **loopMIDI Port**.

### Phase 3: Receive MTC in grandMA3
Finally, we tell grandMA3 to listen to our virtual MIDI cable.

1. Open grandMA3 onPC.
2. Navigate to `Menu > Settings > onPC Local Settings`.
3. Locate **MIDI In Device** and select your **loopMIDI Port** from the dropdown.
4. Locate **MIDI Timecode Slot** and assign it to your desired Timecode Slot in MA3.

** That's it! Your grandMA3 onPC will now follow your incoming LTC signal.**

---

## 🍏 Mac Users (macOS Alternative)
The process on a Mac is much simpler because macOS has built-in virtual MIDI routing, and there is a dedicated app for this translation.

1. Instead of using Reaper, simply download and use **[Lockstep](https://macdownload.informer.com/lockstep/)**.
3. Lockstep will automatically listen to your audio interface input and translate it to MTC, sending it out directly into grandMA3.
