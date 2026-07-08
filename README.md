# BioAgent releases

Public distribution channel for [BioAgent](https://github.com/SimonGrund/bioagent)
(private repo). This repo contains no source code — only built installers and
the `latest*.yml` manifests that installed apps poll via electron-updater.

Download the newest installer from the [Releases](https://github.com/SimonGrund/bioagent-releases/releases) page:

- **macOS** — local models run on Metal (Apple GPU) out of the box
- **Windows / Linux** — CPU inference; if you have an NVIDIA GPU, use the
  CUDA builds at [bioagent-releases-cuda](https://github.com/SimonGrund/bioagent-releases-cuda) instead

Apps update within the channel they were installed from.
