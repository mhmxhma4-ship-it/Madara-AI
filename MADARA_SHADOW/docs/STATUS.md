# Investigation status

Last updated: 2026-11-22

## Progress snapshot

The investigation has moved beyond initial APK extraction and Java decompilation. The following items were reported during prior work:

- APK contents extracted.
- JADX decompilation completed.
- Native libraries identified.
- Some configuration/profile material inspected.
- Native symbol/string/disassembly analysis started.
- `libudpgw.so` ARM64 JNI/thread behavior examined in part.
- A native JNI report of 11,040 lines was generated.
- `SocksVpnService.start(...)` flow was examined from a decompiled excerpt.

## Separate progress measures

- **Investigation progress:** not assigned a numeric percentage in this baseline because the full evidence set and complete reports are not available for independent verification in this GitHub workspace.
- **Complete product progress:** not complete. No complete independently implemented Android application, native VPN integration, token/access service, or verified installable APK has been established here.

These percentages must remain separate in future updates. Do not claim tested progress without a reproducible test result.

## Not yet complete / not verified

- Complete source inventory for all ABIs.
- Full review of all 16 Java files.
- Full JNI mapping for every native library.
- Recovery/reimplementation of native behavior.
- Original Gradle/build configuration.
- Independently implemented authentication/token lifecycle.
- Android build, install, VPN connection, UDP, DNS, and reconnect tests.
- End-to-end test results.

## Next steps

1. Preserve all evidence with exact file paths, command lines, and outputs.
2. Import complete text reports when available; do not replace missing evidence with guessed content.
3. Map Java native declarations to exported symbols and JNI registration.
4. Document the native process/thread lifecycle and file-descriptor handoff.
5. Design independent modules only after requirements and boundaries are documented.
6. Add reproducible tests before describing any component as working.
