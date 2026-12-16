# Tenvor Node

Tenvor Node turns a PC with an NVIDIA graphics card into a worker for [Tenvor](https://tenvor.io), a router for open-model AI inference. It runs the model in a sandboxed container, takes requests while the app is running, and records what the node earns.

<p align="center">
  <img src="docs/images/node-setup-invitation.png" alt="Tenvor Node setup: the invitation code step" width="300">
  &nbsp;&nbsp;
  <img src="docs/images/node-serving.png" alt="Tenvor Node window while serving: status, graphics card load and tokens recorded" width="300">
</p>

<p align="center"><em>Screenshots show sample data.</em></p>

> **Alpha, by invitation.** Installing doesn't make a PC a serving node: the network admits a node only after it enrolls with an invitation code. Payouts aren't open yet, and nothing here is a promise of earnings.

## How it works

1. **Install.** Run the Windows installer or install the Linux package ([below](#install)).
2. **Enter an invitation code.** Request one at [app.tenvor.io](https://app.tenvor.io), then type it into the code step of the app. A code works once.
3. **The app checks your card and picks what to serve.** A capable card serves the larger model, `tenvor-fast`. A PC that can't run it serves a set of small models instead (embeddings, a small decision model, a safety check, speech and search ranking). On Windows only `tenvor-fast` is served for now.
4. **It downloads the model and a runtime container.** The model is about 32 GB and comes from `huggingface.co`; the container image comes from `ghcr.io`. The first start can take a while.
5. **It connects to Tenvor and serves requests.** The connection is encrypted. The node takes work only while the app is running and not paused; pause it from the tray icon, for example while you play.
6. **You earn for completed work.** The app shows what your node has done and earned. Payouts aren't open yet.

**What runs on your PC.** The model runs in a container, kept separate from your files and with no network of its own. On Windows the containers live inside WSL2 (the Windows Subsystem for Linux), which setup turns on; the app asks for administrator approval once and may need one restart. On Linux the app installs Podman and NVIDIA's container toolkit for you, with one password prompt. The app also puts an icon in the system tray, where you can pause, resume and quit.

**What it can see and keep.**

- A request's text is held on your PC only while the job runs. It is kept out of logs, the diagnostic export and command lines, and the temporary file that holds it is deleted when the job ends.
- The node isn't told who the buyer is. Jobs carry no account, organisation or address.
- The model runs on your hardware, so while a job is computing its text is in the PC's memory.
- The node keeps its identity in `.decompute/config.json` in your user folder, with the downloaded model beside it. Keep that file private: anyone who has it can act as your node.

## Requirements

| | |
|---|---|
| **Windows** | Windows 10 (21H2 or newer) or Windows 11, 64-bit, with virtualization turned on in the BIOS. Administrator approval once, for WSL2. |
| **Linux** | Ubuntu 22.04 or newer, or Debian 12 or newer, x86-64, with a desktop session. |
| **Graphics card** | NVIDIA, 10 GB of video memory or more. Driver 570 or newer; **580 or newer for RTX 50-series cards.** |
| **Memory (RAM)** | The more video memory the card has, the less RAM it needs: **32 GB** with a 10 GB card, **24 GB** with a 12 or 16 GB card, **16 GB** with a 24 GB card. Less RAM can still serve the small models on Linux. |
| **Disk** | Linux: about 40 GB free. Windows: about 100 GB free on the system drive, because the model is downloaded and then copied into the node's Linux disk. |

Cards a full run has passed on: **RTX 5060 Ti 16 GB** (Windows 11, `tenvor-fast`), **A10G 24 GB** (Linux, `tenvor-fast`), **T4 16 GB** and **Titan Xp** (Linux, small models). Other NVIDIA cards that meet the table may work, but we only name the ones we have run end to end. After setup the node measures the card's speed, and a card that is too slow isn't given work.

## Install

### Windows

1. Download [Tenvor-Node-windows-x64-setup.exe](https://github.com/Blean69/Tenvor_Node/releases/latest/download/Tenvor-Node-windows-x64-setup.exe) and run it.
2. **The installer isn't code-signed yet**, so Windows SmartScreen shows "Windows protected your PC". Click **More info**, then **Run anyway**. To check the file first, compare its SHA256 with the line in the release's `SHA256SUMS.txt` (see [Check a download](#check-a-download)).
3. Open Tenvor Node and follow the steps. If it asks for a restart, restart and open it again.

More in the [Windows guide](docs/install-windows.md).

### Linux

```sh
curl -LO https://github.com/Blean69/Tenvor_Node/releases/latest/download/tenvor-node-linux-amd64.deb
sudo apt install ./tenvor-node-linux-amd64.deb
```

Then open "Tenvor Node" from the applications menu. A node without a desktop can run the worker as a service: see the [Linux guide](docs/install-linux.md).

### Check a download

Each release has a `SHA256SUMS.txt`. Linux: `sha256sum --check --ignore-missing SHA256SUMS.txt`. Windows PowerShell: `Get-FileHash .\<file> -Algorithm SHA256`, then compare. A matching checksum shows the file arrived intact; it doesn't prove who published it, so download only from this repository's [Releases page](../../releases).

## Updates and uninstall

- **Updates:** the app doesn't update itself yet. Download the new installer from the latest release and run it over the old one (quit the app from the tray first).
- **Uninstall:** Windows, Settings > Apps. Linux, `sudo apt remove tenvor-node`. Both keep the `.decompute` folder (your node's identity and the model); delete it to free the space, but only if you no longer need that node.

## About the source

This repository holds the **downloads' documentation only**. It doesn't contain the node's source code, so you can't build the node from it. Releases are built from a private source tree by a continuous-integration pipeline, with the Windows installer and the Linux package built from the same revision, and each release carries a `SHA256SUMS.txt` and `THIRD-PARTY-NOTICES` text files for the third-party software inside. The node's source is planned to be published here, source-available, once its review is finished; until then, nothing in this repository is buildable.

## Support and security

- Questions or problems: [open an issue](../../issues) with your operating system, the file you installed, what you did and what happened, or write to support@tenvor.io. An exported diagnostic helps (Settings, Node tools, Log, then Save diagnostic). It leaves out addresses, folders and keys, but read it before you share it. Never post invitation codes or your `config.json`.
- To report a vulnerability, write to security@tenvor.io. Don't post details in public first.

## Licence

Tenvor's own software is copyright Tenvor Compute LLC and offered under [PolyForm Noncommercial 1.0.0](LICENSE.md). Running an official build as a node on the Tenvor network is covered by the [Provider Terms](https://tenvor.io/legal/provider-terms); by downloading, installing or running a build you accept them. Third-party software in the builds keeps its own licences. The Tenvor name and logo aren't licensed for other products.
