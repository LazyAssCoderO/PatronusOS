# LunariaGlass OS — Low-RAM Linux + Wine Edition (Runs Discord & `.exe` Files)

This GitHub Actions repository builds a bootable 64-bit Live `.iso` powered by a lightweight **Debian Bookworm + Openbox + Wine** base (~250 MB idle RAM) with your custom **LunariaGlass OS** graphical shell running automatically at boot.

## What's Included

1. **Runs Windows `.exe` Files & Discord**:
   - Pre-installs **Wine (`wine` + `wine64`)**, **PulseAudio**, and **NetworkManager**.
   - Includes a one-click **Run Windows `.exe` (Wine)** file picker and a **Launch / Install Discord** button right on the desktop (plus a `lunaria-run-exe /path/to/app.exe` terminal helper).
2. **Smooth Load-Up Animation**:
   - Cubic ease-out crescent splash screen and smooth progress bar on startup.
3. **First-Boot Setup System**:
   - Interactive setup screen to create your local profile name and password/PIN (`~/.lunaria_user.json`).
4. **Smooth Lock / Login Screen with Live Clock**:
   - Displays the real-time clock and date, validates your password, and unlocks with a cubic ease-out upward slide transition.
5. **Liquid Glass UI & LunariaOS Spotify Widget**:
   - Floating top-center Spotify Now Playing widget with Play/Pause and Next Track controls, glass cards, and a floating bottom dock.

## How to Build the `.iso` on GitHub

1. Push all files from this ZIP to a new GitHub repository (`main` branch).
2. Open the **Actions** tab and run **Build LunariaGlass Linux + Wine ISO**.
3. Download the **`LunariaGlassOS-Wine-amd64`** artifact to get `lunariaglass-wine-amd64.iso`.
4. Boot the ISO in VirtualBox, VMware, or QEMU (recommended: **2 GB RAM** if you plan to run Discord + Wine).
