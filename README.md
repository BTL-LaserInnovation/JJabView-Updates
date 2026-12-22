# JjabView public updates

Windows x64 distribution packages for JjabView. This repository contains release packages and public update metadata.

## Windows V2

**[짭뷰 0.1.40 Windows x64 · Release notes](https://github.com/BTL-LaserInnovation/JJabView-Updates/releases/tag/rust-v0.1.40)**

원격 PC에 접속하려면 **Client**, 제어를 받는 PC에는 **Remote**, 장치를 등록하고 관리하는 PC에는 **Server**를 설치하세요. 기존 사용자는 **Settings → 업데이트 실행**에서 각 프로그램을 업데이트할 수 있습니다.

| Windows x64 | 설치 파일 · Installer | 포터블 ZIP · Portable |
|---|---|---|
| 서버 (Server) | [서버 설치](https://github.com/BTL-LaserInnovation/JJabView-Updates/releases/download/rust-v0.1.40/JJabView-server-0.1.40-windows-x64-setup.exe) | [서버 ZIP](https://github.com/BTL-LaserInnovation/JJabView-Updates/releases/download/rust-v0.1.40/JJabView-server-0.1.40-windows-x64-portable.zip) |
| 리모트 (Remote) | [리모트 설치](https://github.com/BTL-LaserInnovation/JJabView-Updates/releases/download/rust-v0.1.40/JJabView-remote-0.1.40-windows-x64-setup.exe) | [리모트 ZIP](https://github.com/BTL-LaserInnovation/JJabView-Updates/releases/download/rust-v0.1.40/JJabView-remote-0.1.40-windows-x64-portable.zip) |
| 클라이언트 (Client) | [클라이언트 설치](https://github.com/BTL-LaserInnovation/JJabView-Updates/releases/download/rust-v0.1.40/JJabView-client-0.1.40-windows-x64-setup.exe) | [클라이언트 ZIP](https://github.com/BTL-LaserInnovation/JJabView-Updates/releases/download/rust-v0.1.40/JJabView-client-0.1.40-windows-x64-portable.zip) |

[SHA-256 확인 파일](https://github.com/BTL-LaserInnovation/JJabView-Updates/releases/download/rust-v0.1.40/SHA256SUMS)

0.1.40은 첫 연결부터 저장한 영상 품질을 적용합니다. 원격 창의 **화면 → 전송 폭**에서 가로 상한을 320~3840px로 지정할 수 있습니다. 제어권을 얻거나 모니터를 전환하면 다음 캡처를 앞당깁니다. **접속 관리**에서는 특정 Client만 연결 해제할 수 있습니다.

Install **Client** on the viewing PC, **Remote** on the shared PC and **Server** on the PC managing devices. Update Client and Remote together for saved display settings on connect, faster capture when taking control or switching monitors, and per-client disconnects.

## Legacy Windows releases

Download the matching Client, Remote or Server ZIP from [Latest release](https://github.com/BTL-LaserInnovation/JJabView-Updates/releases/latest).

Close the applications before the first manual upgrade from 1.0.2 or earlier. Back up the role folder and retain installation settings when replacing it. Keep DLLs, runtime and codec-tools together. Version 1.0.3 and later check this feed at GUI startup and let you update now or later.

Portable packages do not install the optional privileged Remote desktop service. Updates retain settings and keep the previous installation as a recovery backup. Interactive UI/UAC and installed-service update checks remain manual.

Every stable release uses tag `v<major.minor.patch>` and includes three role ZIPs plus `jjabview-update.json` (schema 1, version, notes, role, assetName, size and SHA-256). Publish all four assets together. The application uses the public GitHub Releases API without distributing credentials.

## Windows V2 roadmap

[Video quality and file transfer improvement plan (한국어)](docs/video-quality-file-transfer-plan.md)
