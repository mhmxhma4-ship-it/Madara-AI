# Native/JNI findings

This document records only observations explicitly shared during the investigation. Interpretations remain marked as such until independently reproduced.

## ARM64: libudpgw.so

Reported disassembly target:
`extracted/lib/arm64-v8a/libudpgw.so`

### JNI_OnLoad

A disassembly excerpt showed the symbol:
- `JNI_OnLoad`

An instruction excerpt around the shown address included:
- `sub sp, sp, #0x1a0`

This is not enough on its own to infer all initialization behavior.

### SetUpUdp

A prior analysis of `SetUpUdp` reported:
- function location around `0x44f00`;
- creation of a C++ thread using `pthread_create`;
- detaching of that thread;
- JNI/Java communication.

These are recorded as prior disassembly-analysis findings and should be rechecked against the full disassembly before implementation.

## JNI declarations reported

The decompiled Java/native interface was reported to include names such as:
- `SetUpUdp`
- `Login`
- `CheckUdpOnline`
- `FreeVersion_Check`
- `Ghost`

The complete signatures, registration mechanism, and behavior are not fully available in the current evidence snapshot.

## Related Java-side VPN flow

A previously shared excerpt from `SocksVpnService.java` described:
- `System.loadLibrary(...)`;
- use of `libudpx.so`;
- VPN configuration and startup;
- `tun2socks`;
- `libpdnsd.so`;
- file-descriptor passing.

A reported `start(...)` excerpt (lines 236–268) included:
1. `makePdnsdConf`;
2. native command assembly through obfuscated `C0000` methods;
3. optional authentication/UDP arguments;
4. `Utility.exec`;
5. up to five `System.sendfd` retries;
6. setting `mRunning=true`.

The exact source excerpt is not embedded in this repository yet, so this is a summary, not a verbatim source reconstruction.

## Next evidence needed

- Full JNI report contents or relevant excerpts with symbol names and addresses.
- Complete `SocksVpnService.java` and related Java files.
- Exact `llvm-nm` output for each ABI/library.
- Disassembly around `SetUpUdp`, JNI registration, and thread entry points.
- Runtime logs from an authorized test environment.

Do not infer undocumented protocol details, credentials, server endpoints, or access-control bypasses from symbol names alone.
