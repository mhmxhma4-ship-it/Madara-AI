# MADARA SHADOW

MADARA SHADOW is a reverse-engineering and reimplementation workspace for studying an Android VPN/proxy application from an APK-derived package.

## Evidence-first rule

This repository separates:
- **Observed evidence**: facts present in decompiler output, terminal output, symbol listings, strings, or disassembly shared during the investigation.
- **Analysis**: interpretations that still require confirmation.
- **New implementation**: independently written components; never represented as recovered original source.

The original native C/C++ source and original Gradle project were not present in the supplied archive inventory. The five native `.so` libraries are compiled binaries, not source code. Do not claim that this repository reconstructs their original source.

## Known investigation inputs

The archive was reported to contain:
- 16 decompiled Java source files;
- AndroidManifest.xml and Android resources/configuration;
- five native shared libraries for four Android ABIs;
- a full analysis report (`MADARA_SHADOW_FULL_REPORT.txt`);
- a native JNI analysis report (`MADARA_DEEP_SCAN/JNI_NATIVE_FUNCTIONS.txt`, reported as 11,040 lines).

The actual archive bytes and complete report contents are not available in this repository yet. Only the facts and excerpts explicitly shared in the investigation conversations are recorded here.

## Repository map

- `docs/SOURCE_INVENTORY.md` — known extracted artifacts and limitations.
- `docs/NATIVE_FINDINGS.md` — verified native/JNI observations shared so far.
- `docs/STATUS.md` — investigation progress and what remains unverified.

## Safety and legal boundaries

Only analyze software you are authorized to inspect. Do not use this project to bypass paid access, authentication, licensing, network controls, or third-party protections. Any future token/access system must be independently designed and tested for systems you control.

## Current status

This is the documented foundation of MADARA SHADOW, not a complete recovered source tree, Android build, or functioning VPN client. See [STATUS](docs/STATUS.md).
