# Source inventory (known from shared terminal output)

## Reported archive contents

| Artifact | Known detail | Evidence status |
|---|---|---|
| Decompiled Java | 16 files reported | Inventory summary from prior investigation; individual complete file contents not present here |
| Android manifest | `AndroidManifest.xml` | Reported in extracted directory |
| Android resources | `res/`, `resources.arsc` | Reported in extracted directory |
| DEX | `classes.dex` (about 102 KB) | Reported in extracted directory |
| Native libraries | 5 shared libraries across 4 Android ABIs | Reported from archive/extraction summary |
| Full report | `MADARA_SHADOW_FULL_REPORT.txt` (about 581 KB) | File existence/size reported; full contents not available here |
| JNI native report | `MADARA_DEEP_SCAN/JNI_NATIVE_FUNCTIONS.txt` (11,040 lines) | Report path and line count reported |

## Known ARM64 native library paths

The following paths were explicitly reported:

- `extracted/lib/arm64-v8a/libpdnsd.so`
- `extracted/lib/arm64-v8a/libsystem.so`
- `extracted/lib/arm64-v8a/libtun2socks.so`
- `extracted/lib/arm64-v8a/libudpgw.so`
- `extracted/lib/arm64-v8a/libudpx.so`

Other ABI directories were reported to exist, but their exact filenames have not been fully established in the available conversation evidence.

## Known Java source location

- `jadx_output/sources/net/typeblog/socks/`

A specific source file discussed:
- `SocksVpnService.java`

## Important limitations

- No original C/C++ source files were confirmed in the archive.
- No original Gradle project/build configuration was confirmed.
- Compiled `.so` files cannot be treated as their original source code.
- Do not fabricate the missing Java files, native sources, resources, or archive contents.
- The complete ZIP itself is not attached to this workspace; this inventory is based only on previously shared output and summaries.
