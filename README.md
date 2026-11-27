# Home lab

> A small, reliable platform for automation, storage and local AI, with encrypted backups and key-only access.

## Architecture
```mermaid
flowchart LR
  VPS[Cloud server: automation, storage, file sync] -- nightly encrypted backup --> NAS[NAS: backups and personal data]
  NAS -- copy --> EXT[Offline disk]
  WS[Workstation with GPU: local AI] --- NAS
```

## Principles
- **Backups:** three copies, two media, one off-site; restores are tested
- **Access:** SSH keys only, no passwords, no open admin ports
- **Separation:** services in the cloud, data and backups at home, AI on the workstation

## What runs
- Workflow automation and object storage
- File sync
- Local language models and image generation on the GPU workstation

## Status
In use; backup automation in build.

## Licence
MIT for scripts and sample configs.
