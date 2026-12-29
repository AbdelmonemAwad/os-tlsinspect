<picture>
  <source media="(min-width: 641px) and (prefers-color-scheme: dark)" srcset="https://npuforge.org/readme/top/os-tlsinspect-dark.svg">
  <source media="(min-width: 641px) and (prefers-color-scheme: light)" srcset="https://npuforge.org/readme/top/os-tlsinspect-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://npuforge.org/readme/top/os-tlsinspect-narrow-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://npuforge.org/readme/top/os-tlsinspect-narrow-light.svg">
  <img src="https://npuforge.org/readme/top/os-tlsinspect-light.svg" alt="os-tlsinspect - Chosen TLS traffic decrypted for inspection, off by default. os-xgs-npu turns two, December 2024 to December 2026. Thank you to everyone who tested, reported and contributed. Happy New Year 2027." width="100%">
</picture>

<p align="center">⚠️ <a href="https://npuforge.org/before-you-install/"><b>Before you install</b></a>: no warranty &middot; official source and licence</p>

<p align="center">
  <img alt="status: planned" src="https://img.shields.io/badge/status-planned-lightgrey.svg?style=flat-square">
  <a href="https://github.com/AbdelmonemAwad/os-tlsinspect/actions/workflows/checks.yml"><img alt="checks on main" src="https://img.shields.io/github/actions/workflow/status/AbdelmonemAwad/os-tlsinspect/checks.yml?branch=main&amp;style=flat-square&amp;label=checks"></a>
  <a href="https://www.bestpractices.dev/projects/17983"><img alt="OpenSSF Best Practices" src="https://www.bestpractices.dev/projects/17983/badge"></a>
  <a href="LICENSE"><img alt="licence: BSD-2-Clause" src="https://img.shields.io/badge/licence-BSD--2--Clause-blue.svg?style=flat-square"></a>
  <a href="https://github.com/AbdelmonemAwad/os-xgs-npu"><img alt="part of os-xgs-npu" src="https://img.shields.io/badge/part%20of-os--xgs--npu-9a6700.svg?style=flat-square"></a>
</p>

# TLS Inspection for OPNsense

Optional and off by default: decryption of chosen TLS traffic, with profiles and exception lists, feeding Suricata - while inspection without decryption, by JA4 and SNI, stays the default.

> **Planned - nothing here runs yet.** This repository was opened on 2026-11-16 to hold
> TLS Inspection as a plugin of its own. No code has been written or moved into it, and there is no
> release.

## What it is to do

- decryption profiles, off by default, with exception lists (banking, health, applications that pin their certificates);
- transparent decryption that feeds Suricata;
- decrypted connections kept with the host, and the certificate rollout documented.

## Where it fits

It is one part of the [os-xgs-npu](https://github.com/AbdelmonemAwad/os-xgs-npu) project, which puts OPNsense on Sophos XGS hardware, and works the way its other plugins do: changes by pull request, a release installed from **XGS: Updates**, its Arabic in [opnsense-arabic](https://github.com/AbdelmonemAwad/opnsense-arabic)'s catalogue.

## Licence

BSD 2-Clause - see [LICENSE](LICENSE).
