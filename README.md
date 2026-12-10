# JjabView public updates

Windows x64 distribution packages for JjabView. This repository contains release packages and public update metadata.

## Windows V2

Download the Windows x64 installer or portable ZIP for your role from [JJabView V2 0.1.39](https://github.com/BTL-LaserInnovation/JJabView-Updates/releases/tag/rust-v0.1.39). 0.1.39 adds one-time direct invitations in both standalone Remote and Windows Client, keeps active direct sessions during a Server outage, and shows update progress for each device.

## Legacy Windows releases

Download the matching Client, Remote or Server ZIP from [Latest release](https://github.com/BTL-LaserInnovation/JJabView-Updates/releases/latest).

Close the applications before the first manual upgrade from 1.0.2 or earlier. Back up the role folder and retain installation settings when replacing it. Keep DLLs, runtime and codec-tools together. Version 1.0.3 and later check this feed at GUI startup and let you update now or later.

Portable packages do not install the optional privileged Remote desktop service. Updates retain settings and keep the previous installation as a recovery backup. Interactive UI/UAC and installed-service update checks remain manual.

Every stable release uses tag `v<major.minor.patch>` and includes three role ZIPs plus `jjabview-update.json` (schema 1, version, notes, role, assetName, size and SHA-256). Publish all four assets together. The application uses the public GitHub Releases API without distributing credentials.

## Windows V2 roadmap

[Video quality and file transfer improvement plan (한국어)](docs/video-quality-file-transfer-plan.md)
