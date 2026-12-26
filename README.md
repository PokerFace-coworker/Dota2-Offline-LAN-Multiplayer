# Dota 2 Offline LAN Launcher (Dec 2026)

Play Dota 2 on a local network with no Steam, no internet, and no account required.

`Loader.exe` temporarily patches your own Dota 2 networking DLL, launches the game through a Steam emulator, and reverts every change the moment Dota 2 closes — your files are always left exactly as they were.

![Screenshot](./Screenshot.png)
![Demo](./demo.gif)

---

## Requirements

- Dota 2 installed via Steam or copied from any friend.
- All players on the same local network
- Each player runs their own copy of this bundle

---

## Setup

**First launch only**

1. Run `Loader.exe`
2. The settings panel opens automatically — click **Auto-detect** or browse to `dota2.exe`, enter your player name, click **SAVE**

That's it. Each PC gets a unique player ID generated automatically — no INI editing, no manual configuration.

**Optional: remove the SmartScreen warning**
Right-click `InstallCert.bat` → *Run as administrator* once. Adds the self-signed publisher cert to your trust store and nothing else.

---

## How to play

**Host**
1. Run `Loader.exe`, set your name, click **START**
2. In the Dota 2 console ( `` ` `` key ):
   ```
   map dota gamemode 0
   ```
3. Share the LAN IP shown in the launcher with your friends

**Each client**
1. Run `Loader.exe`, set your name, click **START**
2. In the Dota 2 console:
   ```
   connect <HOST_IP>
   ```

---

## Skin Patch
Free Dota 2 Skin Patch is available here
https://github.com/javadag/dota2-skinforge/releases/tag/v1.7.13


---

## Download without Steam(v7.42a)
https://1024terabox.com/s/1ujiZs4wU6d6DbW3nRjuiyA

---

## Compatibility

Valve's November 2026 Steam update changed how peer authentication works, breaking all previously known LAN workarounds. This patch was written against that update and is confirmed working on **Dota 2 v7.42a** (the current version as of this release).

---

## Notes

- **Dota 2 updated?** START will warn you and do nothing. Wait for a new release.
- **Can't connect?** Allow UDP port **47584** inbound in your firewall.
- **Crash on startup?** Add `-dx11` or `-vulkan` to `ExeCommandLine` in `ColdClientLoader.ini`.
- **"UNABLE TO LOAD PLAYER SHOWCASE"** in your Dota profile is expected — Steam profile features require a real Steam connection.
- Always close LAN-mode Dota 2 before switching back to normal online play.
