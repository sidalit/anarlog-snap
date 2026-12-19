<div align="center">

<img src="snap/gui/anarlog.png" alt="Anarlog logo" width="128" />

# Anarlog

**A local-first AI notepad for meetings.**

[![anarlog](https://snapcraft.io/anarlog/badge.svg)](https://snapcraft.io/anarlog)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64 and arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Anarlog](https://github.com/fastrepl/anarlog), a desktop application for recording meetings, transcribing them and writing notes with AI.

</div>

---

## Getting Started

<a href="https://snapcraft.io/anarlog"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install anarlog
sudo snap connect anarlog:audio-record
sudo snap connect anarlog:password-manager-service
anarlog
```

Launch from the terminal or your application menu. Recording needs `audio-record` for both your microphone and the call audio. A desktop keyring is required to save AI provider API keys; keyless local model servers work without it.

## Configure

Manage transcription, AI providers and preferences in the app. There are no `snap set` options.

| Optional access | Command |
| --- | --- |
| Audio files and exports on removable storage | `sudo snap connect anarlog:removable-media` |

Notes, recordings and downloaded models remain under `~/snap/anarlog/common/.local/share/com.hyprnote.stable/` between updates.

## Limitations

- Anarlog account sign-in and its cloud features (hosted AI, CloudSync, sharing) are unavailable: this build carries no Anarlog cloud configuration.
- The browser meeting extension and the `anarlog` command-line tool are not included.
- Existing notes from a native installation are not imported automatically.
- Application updates are managed by snapd.

## Build

```bash
git clone https://github.com/sidalit/anarlog-snap.git
cd anarlog-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/anarlog-snap/issues).
- **Application bugs:** [report them upstream](https://discord.com/invite/Vk882WS3gF).

## License

Snap packaging: [MIT](https://github.com/sidalit/anarlog-snap/blob/main/LICENSE).
