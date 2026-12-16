# Install on Windows

## Before you start

- Windows 10 (21H2 or newer) or Windows 11, 64-bit, with virtualization turned on in the BIOS (Intel VT-x or AMD SVM).
- An NVIDIA card with 10 GB of video memory or more. Driver 570 or newer, or 576 or newer for an RTX 50-series card.
- 32 GB of RAM, or 24 GB with a 12 GB or 16 GB card, or 16 GB with a 24 GB card.
- About 100 GB of free disk on the system drive. The model is about 32 GB.
- An administrator password once, to turn on the Linux environment (WSL2). Windows may ask for a restart.
- An invitation code. Request one at [app.tenvor.io](https://app.tenvor.io).

## Steps

1. If an earlier build is installed, quit it first (tray icon > Quit).
2. Download the setup file from the [latest release](https://github.com/Blean69/Tenvor_Node/releases/latest/download/Tenvor-Node-windows-x64-setup.exe) and run it. Windows shows "Windows protected your PC" because the build isn't signed. Click **More info**, then **Run anyway**.
3. Open Tenvor Node. It sets up its Linux environment and container runtime. If it asks for a restart, restart, then open it again.
4. Type your invitation code into the code step. Get one at [app.tenvor.io](https://app.tenvor.io). Dashes and spaces don't matter, and the code works once.
5. Leave it running. It downloads the model, fetches its GPU runtime, measures the card's speed, and then takes work. After the code is accepted this can take up to 15 minutes on top of the download. You can pause or quit from the tray icon.

## If the app says WSL is running with older resource limits

Click **Restart WSL**. This closes every WSL window and app on the PC, including Docker Desktop, then restarts the node.

Instead, you can quit Tenvor Node, run `wsl --shutdown` in PowerShell, and open it again.

## RTX 50-series cards

RTX 50-series cards (5060 to 5090) need NVIDIA driver 576 or newer. An RTX 5060 Ti 16 GB has passed a full run on Windows.

## Remove it

Quit the app from the tray icon, then uninstall Tenvor Node from Windows Settings > Apps.

Uninstalling keeps the `.decompute` folder in your user folder. It holds your node identity and the downloaded model, about 32 GB. Delete the folder to free the space, but only if you no longer need that node identity.
