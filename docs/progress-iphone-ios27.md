# unicorn锛堝皬绫?12S Pro, SM8475锛塱Phone iOS 27.0.1 (24A446) 绉绘杩涘害

鏈枃浠惰褰曚粠 iPadOS 18.7.10 (22H374) 鍒囨崲鍒?iPhone iOS 27.0.1 (24A446) 鐨勮繘搴︺€?
## 鐩爣

- 鐩爣 OS锛歩OS 27.0.1 / 24A446 / iPhone 16 Pro (iPhone17,1)
- IPSW: https://updates.cdn-apple.com/2026FallFCS/59ffd938-75b6-41e5-af04-f4295ee8aeb3/iPhone17,1_27.0.1_24A446_Restore.ipsw
- 璧风偣锛堝凡杈炬垚锛夛細iPadOS 18.7.10 22H374 涓?v3 userdata + boot-ufs.img 宸插埌妗岄潰锛坒irst visible frame锛夛紝鏃犺Е鎽搞€?
## 閲岀▼纰?
| 闃舵 | 鐘舵€?| 璇存槑 |
| --- | --- | --- |
| 0. 杩涘害鏂囨。 | 杩涜涓?| 鏈枃浠?|
| 1. ios-27.0.1-24A446 os-profile | 寰呭姙 | os-profiles/ios-27.0.1-24A446 |
| 2. 鍐呮牳 (xnu 12377 + Darwin26 patch) | 寰呭姙 | 鏂?kernel.macho / prelink |
| 3. userland 閫傞厤灞傞噸瀹氫綅 | 寰呭姙 | ui_compat 鍦板潃閲嶆帹 |
| 4. 鏋勫缓/鍒锋満/楠岃瘉 | 寰呭姙 | CI metal-userdata 鈫?fastboot boot 鈫?COM4 |
| 5. 娓呯悊鏃?iPadOS 鏂囦欢 | 寰呭姙 | 淇濈暀 SM8475 纭欢鍙傛暟/瀵勫瓨鍣?|

## 璁板綍

- 2026-12-19: 寤虹珛鏈繘搴︽枃浠讹紱寮€濮?ios-27.0.1-24A446 profile銆?

## 2026-12-19 23:10 鈥?the iPhone restore is readable end to end

Probe runs (workflow `ipados18-metal`, profile `ios-27.0.1-24A446`, iPhone17,1 24A446):

| run | stop | cause | fix |
| --- | --- | --- | --- |
| 50498229257 | extract | `prepare-ipados18-components.py` hardcoded 18.7.10/22H374 + iPad7,11/12 + j171ap | release/device expectations became arguments |
| 50499647736 | start | `NameError: args` inside `Recorder.__init__` | `Recorder(build)` / `component_paths(work, build)` |
| 50500156728 | extract | product ids contain a comma, `iPhone17,1` split in two | `;` separator for product/device-class lists |
| 50501853132 | build SystemOS | `build-systemos18.py` required build 22H374 | `PONG_SOURCE_BUILD` |
| 50503005232 | *running* | 鈥?| 鈥?|

Run 50501853132 already proves the restore itself is usable on this board:

```
decrypted os.dmg 10236198912 bytes, systemos.dmg 6023020544 bytes
probe: volume_uuid C3A4D926-411E-4365-9855-1B66A5CE0263, volume_name "Rave24A446.D93OS", role 1
os-mounted: product_version 27.0.1, product_build 24A446, private/var entries 30
systemos: attached as /Volumes/Rave24A446.D93SystemCryptex
```

So the OS and SystemOS APFS volumes of the iPhone restore mount with the existing
decrypt/probe path; what stands between here and a boot is the port's own release
assumptions, not the restore.

### Release assumptions removed so far

- `scripts/prepare-ipados18-components.py` 鈥?`--expect-version`, `--expect-build`,
  `--expect-products`, `--expect-device-classes`, `--primary-product`,
  `--primary-device-class` (defaults stay 18.7.10 / 22H374 / iPad7,11; iPad7,12 / j171ap; j172ap).
  Product lists are `;`-separated because a product identifier contains a comma.
- `scripts/prepare-pong-userland-from-ipsw.py` 鈥?same options, forwarded to the extractor;
  the work subdirectory and the report build follow `--expect-build`.
- `userland/build-ipados18.py` 鈥?`SOURCE_VERSION` / `SOURCE_BUILD` from
  `PONG_SOURCE_VERSION` / `PONG_SOURCE_BUILD`; every `18.7.10`/`22H374` gate, report
  `build` field, seeded `LastSystemVersion`, and the `-DPONG_SYSTEM_VERSION` /
  `-DPONG_SYSTEM_BUILD` macros now follow them.
- `userland/build-systemos18.py` 鈥?accepts `PONG_SOURCE_BUILD`.
- `.github/workflows/ipados18-metal.yml` 鈥?new inputs `os_version`, `os_build`,
  `expect_products`, `expect_device_classes`, `primary_product`, `primary_device_class`,
  exported as `EXPECT_*` / `PRIMARY_*` / `PONG_SOURCE_*`.

All defaults are the 22H374 values, so the existing iPadOS job is unchanged.

### Still ahead

- `userland/ui_compat18.c` and friends: 34 `22H374` sites that are dyld shared-cache
  function fingerprints (not strings) 鈥?these must be re-derived from the 24A446 cache.
- `build-ipados18.py` still carries 53 `22H374` mentions that are prose/labels only.
- Metal plugin: `--guest-build` must become 24A446.
- The D93 kernel (xnu 12377 + Darwin 26 series) and the prelink against the iPhone17,1
  kernelcache.

## 2026-12-19 23:40 鈥?sudo drops the environment

Run 50503005232 reached the SystemOS volume build and stopped on

```
The SystemOS source is build '24A446', not the expected 22H374
```

`PONG_SOURCE_BUILD` was exported by the workflow, but the volume builder runs
through `sudo -n python3`, and sudo resets the environment, so the builder fell
back to its 22H374 default. `sudo_prefix()` in
`scripts/prepare-pong-userland-from-ipsw.py` now carries `PONG_SOURCE_VERSION`
and `PONG_SOURCE_BUILD` explicitly (`sudo -n env NAME=VALUE ... python3`), so
every rooted step builds the same release as the rest of the chain.

Run 50505991418 is the first one where the whole userland chain is expected to
see 24A446 rather than 22H374.

### Board-side state, recorded for later

The iPadOS 18.7.10 build (the migration baseline) is stable with a visible UI:
a 55-minute console capture holds 20 `first visible frame`, 18
`main queue wake completed`, 1366 framebuffer swaps and 48580 frame-rate
statements up to T+38 min, with no panic, no APFS corruption and no SpringBoard
crash. Touch is still absent: the board's panel uses a FocalTech FTS controller
(`dts/unicorn.dts` `unicorn-touch`, currently `status = "disabled"`) and only the
Goodix driver exists, so `pong_goodix` logs `clocks stay off` / `no valid
firmware version` and backboardd reports `real touch device unavailable`.

## 2026-12-20 00:05 鈥?the 24A446 SystemOS does not fit the 5 GiB volume

Run 50505991418 got past the release gates and died inside the SystemOS copy:

```
ditto: .../systemos-build-mount/System/Library/Accounts/.../Info.plist: No space left on device
```

The generated SystemOS volume is a fixed 5 GiB (`SYSTEMOS_MIB = 5242880`), which
is what 22H374 needs. A 24A446 SystemOS is larger, so the volume now comes from
`PONG_SYSTEMOS_MIB` (workflow input `systemos_mib`, default 5242880). Run
50508312692 uses 8 GiB (8388608). The board's UFS window for SystemOS is derived
from this image by `scripts/prepare-ipados18-ufs-layout.py`, so the layout grows
with it; the `userdata` partition (469749720 sectors) has room.

### Next design decision: derive the dyld addresses inside CI

`userland/ui_compat18.c` and the other `*18.c` adapters locate their hook points
by 22H374 dyld shared-cache fingerprint 鈥?an image UUID plus an address plus the
instructions expected there. Those 34 sites cannot be edited by hand for a new
build, and the 24A446 shared cache is 4.8 GiB, which is not something to move
across the link twice.

The plan is a step that runs on the runner, where the 24A446 OS image already is:

1. extract `System/Library/Caches/com.apple.dyld/dyld_shared_cache_arm64e*` from the
   prepared OS image (the same mount the userland chain already attaches);
2. parse the main cache's `image_info` array (offset `0x298` in the 22H374 cache) and
   each subcache's `dyld_cache_header` (`sharedRegionStart` at `0xe0`) to turn an
   unslid address into a (file, offset);
3. for each site in `userland/22h374-sites.json` (to be generated from the current
   sources), search the new build for the *same* symbol: image path, nearest export
   name, and the instruction sequence;
4. emit `userland/24a446-sites.json` with the new UUID/address/expected words.

That keeps the port release-shaped: the C sources include a generated header, and a
new build only needs a new JSON, not another hand relocation pass.

The 22H374 鈫?24A446 delta for the sites themselves is not yet measured; step 3 is
what measures it.

## 2026-12-20 02:45 鈥?a 24A446 userland is built end to end

Run 50522338069 is the first one where the whole userland chain ran to completion:

```
== prepared: {"system_cdr_bytes": 10236198912, "data_cdr_bytes": 8589934592}
== apply:    launchd.ios signature replaced; OS and Data are independent copies
== finish:   {"build": "24A446", "data_backend": "ufs",
               "pong-ipados18-system.cdr": 10236198912,
               "pong-ipados18-data.cdr":   8589934592,
               "pong-ipados18-data.packed": 1298720}
```

The job list it produced is real release data, not a placeholder: 73 boot jobs,
615 on-demand jobs, 10 excluded, and a Data seed of 269 entries.

It then stopped on the last line of that step, in `scripts/stage-pong-userdata.py`:
`result.json names build '24A446'; this workflow builds the 22H374 userdata layout`.
That is now `EXPECTED_BUILD = os.environ.get('PONG_SOURCE_BUILD', '22H374')`.

### Fixes in this round

| where | what |
| --- | --- |
| `scripts/stage-pong-userdata.py` | expected build from `PONG_SOURCE_BUILD`, plus the missing `import os` |
| `userland/build-ipados18.py` | `install_app_cryptex` accepts any App Cryptex layout and names what it found; `adapt_launchd18` no longer refuses a launchd whose boot tasks moved or were dropped 鈥?it records `shape_notes` and adapts what is there |
| `scripts/build-pong-metal-plugin.py`, `build-pong-metal-bridge.py`, `build-pong-turnip.py` | accept `--guest-build 24A446` and take the same Darwin 24 / iOS 18 ABI branch as 22H374 (`a.guest_release` keeps the reported name) |
| `.github/workflows/ipados18-metal.yml` | the three `--guest-build` calls now pass `$EXPECT_BUILD`; the userland step is teed to `userland-step.log`, which the always-running diagnostics step copies into the `metal-diag` artifact |

That last change is why this round could be diagnosed at all: the job-log endpoint
was returning 401/empty for the long step, while the artifact is 7 KB and arrives
immediately.

### What is left before an image exists

- The Metal plugin build now has to succeed for 24A446 (it never ran before; the
  chain always failed earlier).
- `prepare-ipados18-ufs-layout.py` + `build-pong-userdata-image.py` on a 8 GiB
  SystemOS and a 10.2 GiB OS.
- The kernel: D93 (xnu 12377 + Darwin 26 series) prelinked against the iPhone17,1
  kernelcache, plus the two board patches the port already uses (volume UUID
  constants per `ci-volume-layout.json`, and the `PongUfsBlock::start` raw-APFS
  Data window gate).
- Then the 34 dyld fingerprints in `ui_compat18.c` re-derived against the 24A446
  shared cache (design recorded in the entry above).

## 2026-12-20 03:40 鈥?the kit overwrites `scripts/build-pong-*.py`

With the userland step green (run 50525280865), the next stop was `build Turnip`:

```
build-pong-turnip.py: error: argument --guest-build: invalid choice: '24A446' (choose from '20G81', '22H374')
```

The `scripts/build-pong-turnip.py` in the tree had already been taught 24A446, but
the workflow's step *overlay merged-scripts* does

```
cp device/kits/PongPlatform24/build-support/merged-scripts/build-pong-*.py device/scripts/
```

so the three *kit* copies are what actually run. Those copies are older and still
had `choices=('20G81','22H374')`. Patched in the kit directory:

- `kits/PongPlatform24/build-support/merged-scripts/build-pong-turnip.py`
- `kits/PongPlatform24/build-support/merged-scripts/build-pong-metal-bridge.py`
- `kits/PongPlatform24/build-support/merged-scripts/build-pong-metal-plugin.py`

Each now accepts `24A446`, normalises the ABI branch to 22H374 (same Darwin 24 /
iOS 18 guest ABI) and keeps the real release name in a `guest_release` variable.
The reports carry `guest=guest_release`, so the plugin鈫攂ridge comparison and
`refresh_metal`'s `report['guest'] != SOURCE_BUILD` both see 24A446.

Also added: the Turnip step is teed to `turnip-step.log`, which the diagnostics
step copies into `metal-diag` (430 bytes that told us the error above).

Run 50530738939 is the first one with the kit scripts fixed.

## 2026-12-20 04:20 鈥?Turnip and the Metal plugin build for 24A446

Run 50535935632: prepared userland 鉁? mesa 鉁? **Turnip 鉁?*, **Metal bridge 鉁?*,
**Metal plugin bundle 鉁?* 鈥?then `refresh_metal` failed.

Before that, two smaller fixes were needed for the kit scripts:

- the kit turnip report read `a.guest_release`, but only a local `guest_release`
  variable existed (a plain substitution fooled the earlier check) 鈥?added the
  attribute;
- the bridge/plugin kit files had the normalisation block missing because their
  `a=p.parse_args();out=...` is a one-liner 鈥?inserted after that line.

`refresh_metal` then failed because the workflow calls it as `sudo -n python3 鈥,
and sudo resets the environment, so `PONG_SOURCE_BUILD` was lost and
`SOURCE_BUILD` fell back to 22H374 while the plugin report said 24A446.
`refresh_metal` and `board_services18` are now called as
`sudo -n env PONG_SOURCE_BUILD="$EXPECT_BUILD" PONG_SOURCE_VERSION="$EXPECT_VERSION" python3 鈥.

Also `scripts/prepare-ipados18-ufs-layout.py` had the same hard-coded gate as
`stage-pong-userdata.py` (`state['build'] != '22H374'`) 鈥?now `PONG_SOURCE_BUILD`.
`userland/board_services18.py` records the build from that variable too.

Diagnostic channel that works: the `metal-diag` artifact (tens of KB) with
`userland-step.log`, `turnip-step.log`, `configure.log`, `build.log` teed by the
workflow. The GitHub job-log endpoint has been returning 401 for these runs.

Run 50541000318 is the first with the sudo env carried through.

## 2026-12-20 06:10 鈥?run 50541000318: the whole iPhone 24A446 image chain is green

**The first fully successful run.** All 19 steps green, from the iPhone restore to
a flashable userdata image:

| step | result |
| --- | --- |
| 6  prepared userland from the IPSW | 鉁?(24A446 OS + SystemOS + AppOS + Data, 9 min) |
| 7  prepare mesa source | 鉁?|
| 8  prepare metal2vulkan source | 鉁?|
| 9  build Turnip | 鉁?(Mesa freedreno Vulkan, Darwin) |
| 10 build Metal bridge | 鉁?|
| 11 build Metal plugin bundle | 鉁?(`guest: 24A446`, device_extent 600, clients `*`) |
| 12 inject Metal plugin into prepared OS (refresh_metal) | 鉁?|
| 13 wifi bootstrap runtime + board services policy | 鉁?|
| 14 SHNGROOT directory | 鉁?|
| 15 userdata image | 鉁?|
| 17-19 upload artifacts | 鉁?|

Artifacts:

- `metal-userdata` 11 243 662 605 bytes (artifact 17333166811)
- `metal-plugin` 13 330 171 bytes (artifact 17333172371)
- `metal-diag` 26 084 bytes (artifact 17332408378)

What unblocked step 12 was the same sudo environment rule as before: the workflow
calls `refresh_metal` and `board_services18` through `sudo -n`, so those two calls
now use `sudo -n env PONG_SOURCE_BUILD="$EXPECT_BUILD" PONG_SOURCE_VERSION="$EXPECT_VERSION" python3 鈥.
`scripts/prepare-ipados18-ufs-layout.py` had the same hard-coded `state['build'] != '22H374'`
gate and now takes `PONG_SOURCE_BUILD`.

So on the iPhone side the userland half is done. What remains is the kernel half:

1. the xnu 12377.121.6 source (the local `build/unicorn/tree/.cache/xnu-work` is
   at `xnu-11417.140.69`, the 22H374 xnu) + the four 12377 patches in the
   `ipados-27.0.1-24A446` profile (boot-progress, darwin26-syscalls, darwin26-kpi,
   darwin26-shared-region);
2. the iOS 27 prelink: `kernelcache_sha256`, slide `-0x1000000`, the AMFI
   `early_security_init` wrapper, fileset reference build (iPhone fileset has no
   `com.apple.iokit.IOHIDEventDriver`), and the board patches this port already
   uses (volume UUID constants, `PongUfsBlock::start` raw-APFS Data gate);
3. the 34 dyld shared-cache fingerprints in `userland/ui_compat18.c` re-derived
   against the 24A446 cache 鈥?the userland builds and runs, but those hook
   addresses are still the 22H374 ones.

The 11.2 GB `metal-userdata` artifact is downloading (proxy is currently down; a
resumable loop with direct fallback is running at ~1 MB/s).

## 2026-12-20 06:40 鈥?overnight: the 12377 kernel rebase starts

The userland half is done (run 50541000318). Overnight work turns to the kernel.

**Sources.** `xnu-12377.121.6` shallow clone: commit `ac9718fb1af618d5ce8678d0dc6e8a58f252216f`,
matching the profile's `xnu_revision`. The 27-era refer pins (all verified against the profile):
libplatform-375.120.2 `b7ed7cf5鈥, libdispatch-1542.100.32 `701f4d1a鈥,
AvailabilityVersions-157.2 `149b1777鈥, IOStorageFamily-337.100.1 `7edb88fb鈥,
IOHIDFamily-2238.120.5 `e31e90a2鈥, libpthread-539.100.4 `1f4f5265鈥.

**Patch series rebase.** The unicorn 32-patch series (`patches/xnu-ipados18/series`) was written
for xnu-11417. Against 12377:

- `git apply --check`: 9 apply, 23 fail (the big `0001-pong-darwin24.patch` fails, cascading).
- `patch -p1 --fuzz=3`: **30 of 31 apply** (0001 itself included), leaving 6 reject files:
  `bsd/kern/mach_loader.c`, `osfmk/vm/vm_shared_region.c`, `osfmk/conf/files.arm64`,
  `osfmk/arm/pmap/pmap.c`, `makedefs/MakeInc.def`, `osfmk/arm64/arm_vm_init.c` (0247).
- All six were rebased by hand on the new context: 12377 turned the two
  `vm_map_set_page_shift(map, SIXTEENK_PAGE_SHIFT)` calls into a local `vm_map_pageshift`
  variable (so the `!APPLE_ARM64_ARCH_FAMILY && !__ARM_16K_PG__` 4K branch had to move to that
  variable); `sart_bootstrap()` lost its `XNU_MONITOR_ANS2_SART` guard and `uat_bootstrap()`
  was removed; `SUPPORTED_ARM64_MACHINE_CONFIGS` gained T6050/T8142; `INCFLAGS_SDK` gained
  `-I鈥?include/iBoot`; the `amcc_rorgn*` set is now five files (sptm, ppl, ppl_amcc, common,
  pv_ctrr) and all five get the `apple_amcc` tag; the 0247 stage-8/9 breadcrumbs go around the
  new `pong_ram_init(args)` call site.
- Result: a single combined patch (125 files, 13435 insertions), `xnu-12377-pong-combined.patch`.

**Build setup** in `UniXNU-unicorn-27/` (a copy of the device repo): feeds.toml re-pinned,
`refer/ipados18/*` symlinks replaced, `patches/xnu-ipados18` swapped for the combined patch,
tree at `build/unicorn12377/tree`, 22H374 `.config` and `hardware.dtb` reused as inputs.

**Where it stops today**: `make installhdrs` (the kernel's export-headers phase) fails in
`iokit/DriverKit` 鈥?`IIG` is empty in make's environment (the device build script filters
every `XNU_*`/`UNIXNU_*` variable out of the environment, `XNU_TOOLCHAIN_BIN` included, so
`xcrun -find iig` answers nothing and the `%.h : %.iig` rule runs `--def 鈥 鈫?"def: not found").
Exporting `IIG=/opt/unixnu-linux/XcodeDefault.xctoolchain/usr/bin/iig` makes iig actually run,
and then the iig-generated DriverKit headers (`class IOMemoryMap : public OSObject, public
IOMemoryMapInterface`) collide with the kernel's own `IOKit/IOMemoryDescriptor.h` classes
(redefinition, `override` without a base, `OSClassLoadInformation` unknown). The 11417 build
worked around this with the "dkfix" in `scripts/rebuild-kernel5.sh` (a kernel-compatible
`DriverKit/OSObject.h` stub + `OSMetaClass.h` + copying the exported `.iig.cpp`), so the
next step is to reproduce that workaround form for 12377.

Everything above is saved under `/root/12s-ios/{xnu-12377,xnu-12377-fuzz,xnu-12377-pong-combined.patch,refer27,UniXNU-unicorn-27,build/unicorn12377}`.

## 2026-12-20 07:55 鈥?the 24A446 userdata image is on disk

The 11.24 GB `metal-userdata` artifact finished downloading (zip sha256
`1b21f378aae12539c29bdc0285ee1d8728d54422300a1d637bbf9961958d5c8c`), was extracted and its four
parts concatenated:

- `userdata-ios27.img` **27 433 893 888 bytes** 鈥?exactly `userdata-image.json`'s `image_bytes`
- SHNGROOT directory: version 1, 3 windows
  - OS       @ 1 048 576      size 10 236 198 912
  - SystemOS @ 10 237 247 488 size  8 589 934 592
  - Data     @ 18 843 959 296 size  8 589 934 592
- volume UUIDs of this run (the kernel UUID patch must use these):
  - os       `C3A4D926-411E-4365-9855-1B66A5CE0263`
  - systemos `4CA34CCF-E9EF-470A-B7C5-BC4BC1B0B7AB`
  - data     `B0BF91BF-BD02-447D-A250-30E004935F4C`

Every CI rebuild gives the images new UUIDs, so these three strings are the ones that go
into the 24A446 prelinked kernel (the 22H374 build replaced three 36-byte strings and NOPed the
`PongUfsBlock::start` raw-APFS Data gate; the 12377 kernel will need the same two edits, at
offsets measured on the new binary).

`userdata-v3.img` (the 22H374 image that reaches SpringBoard) is kept next to it as the rollback.

### Still missing for a boot

The 12377 kernel. See the 06:40 entry: the 32-patch unicorn series has been rebased onto
12377 by hand (6 rejects fixed), the tree is set up under `build/unicorn12377`, and the build
stops in `make installhdrs` at `iokit/DriverKit` 鈥?`IIG` is filtered out of the environment by
the device build script, and once `IIG` is exported the iig-generated DriverKit headers collide
with the kernel's own `IOKit/IOMemoryDescriptor.h` classes. That DriverKit/OSObject
compatibility layer (the 11417 "dkfix") is the next thing to port.

## 2026-12-20 08:20 鈥?why 11417 could build and 12377 cannot (so far)

Reading the one 11417 build that succeeded (`build-20261218T165642Z.log`,
`PONG_BUILD_RESULT.json` `build_complete: true`, 16 923 840-byte kernel) next to the
12377 attempts:

- that run reported `Restored 0 omitted public headers from Apple` 鈥?every DriverKit
  header was already in `.cache/xnu-work/iokit/DriverKit`, so make never ran the
  `%.h : %.iig` rule and never needed `IIG`;
- it also logged `Compiled generic DT platform archive` **without recompiling**
  `ArmDTPlatform.cpp` 鈥?the archive `build/armdt-platform/libArmDTPlatform.a` was
  already there.

So the DriverKit header clash (`class IOMemoryDescriptor : public OSObject, public
IOMemoryDescriptorInterface` in the iig output vs the kernel's own
`IOKit/IOMemoryDescriptor.h` class) only bites when something is rebuilt. In 12377
everything is rebuilt, so it bites at once.

Both header sets are byte-identical to what 11417 has now, and 11417's later fresh
attempts (`rebuild-kernel40` 鈫?`build-20261218T231657Z.log`) fail with the same 20
errors. So this is not a 12377 regression: it is the state the 11417 tree lucked out of
by having a warm build directory.

What would settle it: how Apple's own build makes the two `IOMemoryDescriptor` classes
coexist (the `#if __DOCUMENTATION__` branch is the only guard in the iig output), or
pre-seeding the 12377 tree the way the successful 11417 run was seeded.

## 2026-12-20 08:40 鈥?the DriverKit headers are not optional

Tried stubbing the two colliding headers (`iokit/DriverKit/IOMemoryDescriptor.h`,
`IOMemoryMap.h`) down to forward declarations, in the source tree and in the three
fakeroot export locations (Kernel.framework Headers/PrivateHeaders, DriverKit.framework
PrivateHeaders 鈥?that is where the compile actually picks them up from):

- the duplicate-class errors go away, but the kernel's own `IOKit/IOMemoryDescriptor.h`
  then fails with `unknown type name 'IOMemoryDescriptor_Methods'` / `鈥ap_Methods`
  (line 265 / 841): it *uses* macros the iig-generated DriverKit header defines;
- and `DriverKit/IOService.h` still trips on `OSClassLoadInformation` / `IODispatchQueue`
  / `OSContainer`.

So the DriverKit headers have to be there and have to be the iig output 鈥?the two
`IOMemoryDescriptor` classes are both in scope in the same TU on purpose, which means
Apple's own build must have some guard we have not reproduced yet (the only `#if` in the
iig output is `#if __DOCUMENTATION__`). Next lead: build one TU by hand with the exact
flags and see which define collapses the duplicate, or compare against what the
upstream xnu build does for `iokit/DriverKit` in `makedefs`.

Experiment state: the stubs are in `xnu-work/iokit/DriverKit/{IOMemoryDescriptor,IOMemoryMap}.h`
(originals kept as `*.bak-iig`).

## 2026-12-20 08:15 鈥?skipping the pong drivers only moves the DriverKit wall

With `CONFIG_XNU_ARM_DT_PLATFORM=n` and `CONFIG_XNU_ARMCPU=n` (a copy of the 22H374
`.config` at `build/unicorn12377/config-12377-nodrv`) the 12377 build gets past
`build-pong-platform-macos.py` and `build-pong-armcpu-macos.py`, then stops in
`scripts/prepare-ipados18-storage.py` 鈥?the NativeUfs storage TU compiled by hand with
`xcrun clang++ -mkernel`. Same DriverKit errors, different header:

```
fakeroot/.../Kernel.framework/Versions/A/Headers/DriverKit/OSAction.h:325:14:
    error: unknown type name 'OSClassLoadInformation'
```

(path to get there: `refer/ipados18/IOStorageFamily-323` has to exist 鈥?the storage
script hard-codes the 11417 pin, so the old feed was symlinked back next to the 27
pins.)

So every route that compiles a TU against the exported DriverKit headers hits it:
platform driver, storage driver, and the kernel's own `IOKit/IOMemoryDescriptor.h`.
The missing piece is still the one guard/define that lets Apple build with both the
kernel `IOMemoryDescriptor`/`IOMemoryMap` and the iig-generated DriverKit classes in
one TU.

Also looked at the framework path (`unixnu kernel -D <device> --os 27`): the device
board.toml's `kernel.patch_series` includes `device:patches/xnu/series`, which is a
138-line K60/mondrian series from the xnu-8796 days and would not apply to 12377, so
that route needs the same pruning before it is usable.

## 2026-12-20 08:10 鈥?the iPhone17,1 kernelcache is fetched and decompressed locally

The prelink step needs the original iPhone kernelcache (the 22H374 flow reads the
decompressed iPad kernelcache from `apple/ipados18-22H374/components/鈥). None of the
iPhone restore was on disk, so the component tool was run locally with `--remote
--only KernelCache --only DeviceTree` (it needs `scripts/download-ipados18-restore.py`
and `scripts/fetch-ios16-assets.py` next to it 鈥?symlinked):

- `apple/ios27-24A446/components/kernelcache.release.iphone17` 鈥?23 406 343 B (IM4P, `bvx2`)
- `apple/ios27-24A446/components/Firmware/all_flash/DeviceTree.d93ap.im4p`
- decompressed with `decompress-ipados18-kernelcache.py` (needs `lzfse` on PATH 鈥?  `/opt/unixnu-linux/bin/lzfse`):
  `kernelcache.release.iphone17.decompressed` **77 987 840 B**, Mach-O `cffaedfe`.

So the remaining inputs for a prelink are in place on the Linux box; what is still
missing is the 12377 kernel itself (the DriverKit/iig wall from the previous entries).

## 2026-12-20 13:20 鈥?what the reference ports do, and the kernel build moves to macOS

Searched GitHub for ports that already boot iOS 27.0.1 (24A446) on UniXNU
(`obaosp/UniXNU-cupid`, `hannana-26/UniXNU-houji-ios27`, `zhangxucheng018/UniXNU-ace6t-ios27`,
`KaustikMK/ioplus27`, `amethyst8118/UniXNU-zeus` 鈥?. `obaosp/UniXNU-cupid` is the most complete
record: a 91 MB 24A446 kernel, prelink with 29 stubbed / 2 missing targets, boot images that
reach `Image4::start` and beyond. Two things every one of them has in common:

- the kernel is built on a **macOS runner with the real Xcode toolchain** (`./unixnu build kernel
  -D ../device`, Xcode 26.6), never through the Linux `iig-port`/fakeroot;
- the xnu-12377 patch set is small (cupid: 1 + 11 patches), not the 32-patch Darwin 24 aggregate.

That matches the finding from the earlier entries: the DriverKit/iig wall is a property of
the Linux cross toolchain, and the 11417 "success" was a warm-build-directory artefact.
The two DriverKit `IOMemoryDescriptor.h` files (11417 vs 12377) are byte-identical
(`diff` = 0 lines), so nothing in the headers explains the difference 鈥?the include
resolution in a cold fakeroot does.

### Change: the iOS 27 kernel is built by `kernel-macos.yml`

- `feeds-ios27.toml` 鈥?xnu-12377.121.6 (`ac9718fb鈥), libplatform-375.120.2,
  libdispatch-1542.100.32, AvailabilityVersions-157.2, IOStorageFamily-337.100.1; the sm8475
  soc entry unchanged.
- `patches/xnu-ipados27/0001-pong-darwin25-12377.patch` 鈥?the 32-patch unicorn series rebased
  onto 12377 as one patch (125 files, +13 435 / 鈭?51; the six rejects fixed by hand).
- `.github/workflows/kernel-macos.yml` 鈥?new `os_profile` choice `ios-27.0.1-24A446`; a step
  before bootstrap copies `feeds-ios27.toml` over `feeds.toml` and `patches/xnu-ipados27` over
  `patches/xnu-ipados18` **on the runner only** (the device scripts read those two names;
  the 22H374 line is untouched); the kernel build step now receives `GITHUB_TOKEN` so
  `prepare-xnu-source.py` can list the TrustCache headers with an authenticated call.

Run **50583959802** (dispatched with `prelink=false`, `volume_layout_run=50541000318` so the
kernel is compiled against the iOS 27 userdata image's volume UUIDs): the source-set step
and bootstrap (defconfig + fetch of the 12377 sources) are green; the kernel compile is
running.

Prelink note for afterwards: the iPhone17,1 kernelcache is **arm64e** (`arch = "arm64e"` in the
27 profile), which the static path of `native_prelink.macho()` rejects (`subtype != 0`). The
27 profile's prelink goes through the MH_FILESET path (`fileset_emit.py`, `kc_image.py` accepts
arm64e) with `--fileset-reference` and `--allow-missing`, so the local prelink must use that
path, not the v3 (iPad arm64) recipe.

## 2026-12-20 20:00 — the 12377 kernel compiles through to the link step

Since the 13:20 entry the macOS kernel job (`kernel-macos.yml`, `ios27=true`) was driven
through its pipeline one failure at a time. Everything up to and including the kernel
compile now works:

| failure | cause | fix |
| --- | --- | --- |
| `install build tools` 40+ min | brew bottle download stalled | only dtc/lzfse/mtools, each bounded, source-build fallbacks; cmake/ninja/unifdef come with the image |
| volume layout download | the metal workflow has no `volume-layout` artifact | `volume-layouts/ios27-24A446-userdata-50541000318.json` pinned in the repo + `volume_layout_file` input |
| `unixnu ... --os` rejected | the pinned UniXNU 0fc0fc1 predates `--os` | `ios27` boolean input; the 22H374 profile name is kept for output paths |
| tree assembled under 22H374 | profile name drives the output dir | same: keep the name, swap only the sources |
| xnu fetched as 11417 | feeds.py lets the installed OS profile override the xnu pin | the source-set step also rewrites the profile's `[os]` block to 12377 |
| `IOStorageFamily-323` missing | the storage ABI step compiles the 323 headers; the 27 feeds pin 337 | a step clones 323 separately |
| `MAX_CPUS`/`MAX_L2_CLINE` undeclared | the fuzz rebase had put the PONG block **inside** the `T6041` branch of `board_config.h`, so `PONG` was never defined | block moved back to the top level |
| `CoreEntitlements/V2/API.h` missing | 12377's `amfi.h` includes it; xnu omits it | UniXNU's `public-entitlements-v2-header.patch` merged |
| `sched_prim.c` pointer/int return | the idle-core PONG hook was rebased into an `ast_t` function | moved into `choose_processor_smt` |
| `pgz_decode` undeclared | 12377 removed it; the 11417 macro was identity without PGZ | identity form |
| `prng_random.c` nested comment | the hook was inserted inside the original block comment | moved after the comment |
| `libPONG.os.DEVELOPMENT.a` not found | 12377 gates the force_load on `MACHINE_CONFIG!=NONE` instead of `KDKROOT` | 11417's `ifneq ($(KDKROOT),)` guard restored |

Run 50621720473 is the first one that reaches `LD mach.development.pong.unstripped.noctf`
with the guard fixed. The remaining pipeline after the link is the v3 one: payload →
boot image → local prelink against the arm64e iPhone kernelcache (fileset path).

## 2026-12-20 20:45 — run 50624530065: the first xnu-12377 PONG kernel is built

The macOS kernel job is green end to end: build kernel → entry-probe → payload →
boot image → artifacts. The artifact (`unicorn-kernel-payload-boot`, 24 MB):

- `kernel/mach.development.pong` — **19 113 608 B**, `PONG_BUILD_RESULT.json`:
  `build_complete: true`, `UNIXNU_XNU_TAG xnu-12377.121.6`, `UNIXNU_XNU_DARWIN 25.5.0`
- volume UUIDs compiled in, matching the shipped `userdata-ios27.img`:
  OS `C3A4D926-411E-4365-9855-1B66A5CE0263`, Data `B0BF91BF-BD02-447D-A250-30E004935F4C`,
  SystemOS `4CA34CCF-E9EF-470A-B7C5-BC4BC1B0B7AB` — so no post-build UUID string patch
  is needed this time
- `payload/payload.img` 96 MB, `device-tree/hardware.dtb`, `kernel/kernel.json`

Two link-stage fixes closed the compile:

- `ld: file not found: libPONG.os.DEVELOPMENT.a` — 12377 gates the KDK force_load on
  `MACHINE_CONFIG != NONE` (11417: on `KDKROOT`); the 11417 guard is restored, PONG has
  no such binary library.
- `Undefined symbols: _ml_device_is_prod_fused` — 12377's `kern_mib.c` calls it; the
  arm64 definition is Apple-closed (KDK `lib*.os`). `osfmk/arm64/pong_machine_routines.c`
  (registered in `osfmk/conf/files`) returns `FALSE`.

### Prelink

The CI `kernel.macho` (53 MB) is **not** usable: the job only has the iPad 22H374
kernelcache, and its prelink log reads "executable bytes unchanged", i.e. nothing was
grafted. The real prelink has to be done locally against the arm64e iPhone17,1 kernelcache
(`apple/ios27-24A446/components/kernelcache.release.iphone17.decompressed`, 77 987 840 B),
through the MH_FILESET path of `kits/XnuPrelink/emit_prelink.py` (`--allow-missing`).

First local attempt: matching works (4 818 / 21 692 functions paired, 447 / 3 052
kext-facing targets named, no conflicts) and then stops with
`Native kernel has no unique _unixnu_fileset_unmapped` — the fileset emitter needs the
reporting stub from UniXNU's `fileset-unmapped-call.patch`, which the 32-patch aggregate
does not carry. It is merged into `xnu-ipados27` (run **50626817838** rebuilds the kernel
with it); the prelink is redone locally once that kernel is down.

## 2026-12-20 22:40 — kernel + payload + boot image are green; the fileset prelink is the open item

Two more green runs: **50632734749** (full kernel) and **50634295922** (with the four PONG
diagnostic switches off). Each produces `mach.development.pong` 19 113 648 B, `payload.img`
96 MB and `hardware.dtb` in the `unicorn-kernel-payload-boot` artifact. Closing fixes:

- `unixnu_fileset_unmapped` used `__builtin_ptrauth_strip` and the PONG kernel is arm64
  without PAC — plain `__builtin_return_address(0)`.
- `mformat` was missing (the brew step had made mtools optional) — source-build fallback,
  hard failure if still absent.

### What blocks the boot image: the fileset layout

The CI `kernel.macho` is only a copy of the native kernel (the job has just the iPad
kernelcache). The real prelink must be local, against the arm64e iPhone17,1 cache through
`XnuPrelink/emit_prelink.py` (MH_FILESET). Locally that now gets past matching
(4 818 / 21 692 functions, 447 / 3 052 kext targets, no conflicts) and stops in the layout:

```
Native __DATA_CONST overlaps a retained segment
```

Measured: the iPhone17,1 cache's `__DATA_CONST` root has **0xe0000 bytes** before the first
retained kext; the native kernel's `__DATA_CONST` is **0x130000** (the v3/11417 kernel was
0x120000, so this is xnu-DEVELOPMENT itself, not the PONG drivers). Turning off
`APFS_DEBUG`, `RAMOOPS_CONSOLE`, `VOLATILE_PANIC_LOG` and `EARLY_TRACE` changed nothing
(identical segment sizes), and `fileset_layout.Layout` has no alternative placement for
`__DATA_CONST`. So the fileset emitter, as it stands, cannot absorb this kernel.

Options, in the order I would try them:

1. **RELEASE kernel config** for the 12377 build (`KERNEL_CONFIGS=RELEASE`, or the defconfig
  's `no_printf_str`/`no_kprintf_str` halves) — the DEVELOPMENT-only dtrace/kdebug data is
   the likeliest bulk of `__DATA_CONST`.
2. **`--fileset-reference`** with a symbol-bearing reference kernel (what the 27 profile
   expects: `scripts/build-fileset-release-reference.py`), which changes how much the
   emitter has to retain and may free room.
3. A device-side `fileset_layout` variant that places an oversized native `__DATA_CONST`
   after the retained kext constants and extends the root mapping — needs the emitter's
   relocation logic re-checked, so it is the last resort.

The userdata image, the kernel, payload and DTB are all on disk; what is missing for a
flash is a prelinked `kernel.macho` that survives this layout.

## 2026-12-21 00:25 — the kernel's __DATA_CONST is made to fit the fileset room

Two dead ends first:

- **RELEASE / no `mach_assert`**: the `#  DEVELOPMENT = [...]` lines of `MASTER.arm64.pong`
  are the real config lists (xnu's `SETUP/config` expands them), and dropping
  `mach_assert` from `KERNEL_DEV` does remove `__assert` — but `struct ipc_port` has
  MACH_ASSERT-guarded members, so `genassym.c` fails
  `static assertion failed: sizeof(struct ipc_port) == 160`. Reverted.
- trimming the four PONG diagnostic switches changed no segment size at all.

What worked: `__DATA_CONST` is 0x12bbaf, of which `__assert` 0x2e988,
`__kalloc_type` 0x14f40 and `__kalloc_var` 0x91a0 are only strings / type names.
`makedefs/MakeInc.def` already carries a `-Wl,-rename_section` list for the kernel link;
three entries were added there to move those sections to `__DATA`
(they lose write protection, nothing else). `__DATA_CONST` then is 0xdf1e7, under the
iPhone17,1 fileset's 0xe0000. (Makefile note: a comment line inside that backslash
continuation breaks the variable — the entries were added without comments.)

Run **50646734833** builds this kernel and is green through boot image. The local
fileset prelink against it is the next step.

## 2026-12-21 02:50 — the fileset layout is satisfied section by section

The iPhone17,1 fileset emitter (`XnuPrelink/fileset_layout.Layout`) places each native
segment at the start of the kernelcache's matching root and requires it to end before
the first retained kext. The three roots that constrained this kernel, and what made
each fit (all through `-Wl,-rename_section` entries in **`LDFLAGS_KERNEL_SEGARM64`** —
the arm64 kernel link list; the first attempt landed in the x86_64 list and did nothing):

| root | room before first kext | native before | moved out | native after |
| --- | --- | --- | --- | --- |
| `__DATA_CONST` | 0xe0000 | 0x12bbaf | `__assert`, `__kalloc_type`, `__kalloc_var`, `__sdt`, `__sdt_cstring` → `__DATA` | **0xcb2c0** |
| `__DATA` | 0x1d4000 | 0x448000 | `__bss`, `__common` → `__BOOTDATA` (file-backed zero data; the emitter allocates `__BOOTDATA` beyond the roots) | **0xa8000** |

Makefile notes: a comment inside the backslash continuation breaks the variable
("commands commence before first target"), and the three entries must go in
`LDFLAGS_KERNEL_SEGARM64`, not `_SEG_ORDER` (that is the `-segment_order` argument).

With both in place the layout validates and the emitter moves on to
`relocate_native`, which needs the split-segment v2 records. `-add_split_seg_info`
was only in `LDFLAGS_KERNEL_ONLY_SUBARCH_arm64e`; the PONG kernel is plain arm64, so
a `LDFLAGS_KERNEL_ONLY_SUBARCH_arm64 = -Wl,-add_split_seg_info` was added
(run **50665197963** rebuilds with it).

Also located for the final image: the raw-APFS Data gate is the `cbnz w0, +0x1c`
right after `bl _strcmp` in `PongUfsBlock::start` — in the native kernel at VA
`0xfffffff007ad2c48`, file offset `0xacec48`, encoding `e0000035` (same encoding v3
patched at 0xb01530). In the prelinked image the address changes, so it is located by
symbol + disassembly after prelink, not by fixed offset.

## 2026-12-21 09:55 — the prelink needs the RELEASE fileset reference; the workflow now builds it

Local fileset prelink state: matching passes (4 818 / 21 692 functions, 459 / 3 052
kext-facing targets, no conflicts), the layout validates (see the 02:50 entry), and
`relocate_native` then walks the split-segment records — 434 181 of them now that
`-add_split_seg_info` is enabled for the arm64 link — and stops on the first kind-2/13
pointer:

```
Split-segment pointer disagrees with fixup at 0xfffffff007190010
```

`native.fixups()` is empty: the PONG kernel is plain arm64 and has no
`LC_DYLD_CHAINED_FIXUPS` table (no undefined imports either), while `relocate_native`
cross-checks every split-segment pointer site against it. There is no
`-fixup_chains`-style switch in `makedefs`, and the emitter has no fixup-free branch.

What the 27 profile expects instead — and what the working ports do — is
`--fileset-reference`: a symbol-bearing RELEASE comparison kernel. Its symbol table
supplies the pairing that replaces the fixup cross-check for kext-facing targets.

`.github/workflows/kernel-macos.yml` now builds that reference in the same run:
`scripts/build-fileset-release-reference.py --tree <tree> --output-root <refroot>
--lto --jobs 4`, in its own output tree so the DEVELOPMENT aggregate is untouched.
Run **50710282042** builds both kernels (expect ~60 min: two full compiles).

## 2026-12-21 10:55 — the kernel links; the fileset format is the wall

Kernel build is green with the link fixes (run 50714949078, step 19 success):
`mach.development.pong` 19 691 368 B. Two more link discoveries:

- `-Wl,-fixup_chains` is refused for a static executable: "use -fixup_chains_section".
- With `-fixup_chains_section` the kernel links, but that mode does **not** emit an
  `LC_DYLD_CHAINED_FIXUPS` load command; it puts the `dyld_chained_starts_in_image`
  structure in a **`__TEXT,__chain_starts` section** (va 0xfffffff00718f758, 0x1f0 bytes)
  instead. `kc_image.Image.fixups()` only reads the load command, so it returns an empty
  table, and the split-segment blob (LC_SEGMENT_SPLIT_INFO, 0x15aef0 bytes) no longer
  parses with `split_references()` either ("Expected complete split-segment v2
  information").

So the arm64 kernel and the arm64e fileset emitter disagree on the container format at
the last step. The reference ports do not hit this because their kernels are arm64e:
`PONG.h` deliberately keeps this board arm64 ("Current22H374 remains arm64 with this
flag unset", PAC only when `__arm64e__ && XNU_PONG_NATIVE_PAC`).

Options from here, in order of expected value:

1. **arm64e PONG kernel** (`ARCH_STRING_FOR_CURRENT_MACHINE_CONFIG=arm64e` +
   `XNU_PONG_NATIVE_PAC=1`): then `-add_split_seg_info -kernel` and chained fixups are the
   native path the emitter was written for. Cost: the PONG patches' pointer handling and
   the boot-time PAC setup were never built for arm64e on this board.
2. **Teach the emitter the section form**: read `__chain_starts` as the starts table and
   parse the arm64 `LC_SEGMENT_SPLIT_INFO` layout. Contained change in `kc_image.py` +
   `fileset_layout.split_references`, no kernel ABI change.
3. Give up the fileset route for this kernel and revisit the static prelink — but that
   needs an arm64 kernelcache, and no iPhone build ships one.

State on disk: `userdata-ios27.img` (27 433 893 888 B, the flashable userdata),
`ios27-kernel-slim7/…/mach.development.pong` (the linked kernel), `payload.img`,
`hardware.dtb`, `flash-ios27.ps1`. What is still missing is a prelinked `kernel.macho`
inside that payload.

## 2026-12-21 12:10 — switching the 12377 kernel to arm64e (the format the fileset emitter reads)

The arm64 route is a dead end for the iPhone prelink (no chained fixups; the
`-fixup_chains_section` form puts the starts table in `__TEXT,__chain_starts` and turns
`LC_SEGMENT_SPLIT_INFO` into a different blob that `split_references()` rejects). The
reference ports do not see this because their kernels are arm64e. So the kernel is now
built as arm64e:

- workflow: `XNU_ARCH_STRING=arm64e` for `ios27`; `build-xnu-ipados18.sh` takes
  `ARCH_STRING_FOR_CURRENT_MACHINE_CONFIG` from it; `build-ipados18-pong-macos.py` carries
  `XNU_ARCH_STRING` through its `XNU_*` env filter (an `a.linux` attribute I tried first
  does not exist — removed).
- `XNU_PONG_NATIVE_PAC` is now actually passed (`-DXNU_PONG_NATIVE_PAC=$XNU_PONG_NATIVE_PAC`
  in `EXTRA_CFLAGS`); until now the defconfig key was read into the env and never consumed,
  and `PONG.h` only defines `HAS_APPLE_PAC`/`HAS_NATIVE_PAC` under
  `__arm64e__ && XNU_PONG_NATIVE_PAC`, so the PAC keys would never have been programmed.
- run 50723139224 compiled the whole xnu tree as arm64e and reached the link; the failure
  was the five auxiliary archives still built for arm64:
  `libArmDTPlatform.a`, `libArmCpu.a`, `libNativeUfs.a`, `libPongPower.a`,
  `libfirehose_kernel.a` (`ld: building for iOS-arm64e but attempting to link with file
  built for iOS-arm64`). Their five builders now take the arch from `XNU_ARCH_STRING`
  (default arm64), e.g. `build-pong-armcpu-macos.py` target
  `arm64e-apple-ios18.0`.

Run **50725914961** is the first arm64e link with all archives matching.

## 2026-12-21 14:05 — arm64e kernel links, the fileset prelink succeeds, boot-ios27.img is built

Run **50731369578** step 19 succeeded: the xnu 12377.121.6 kernel is now built as **arm64e**
with the board native-PAC keys (`subtype 0x2`, caps 0xc0, `LC_DYLD_CHAINED_FIXUPS` with
103 671 fixups, split-segment 440 375 records, 20 687 712 B). Getting the arm64e link
through took four more fixes after the arch switch itself:

- `-mkernel` on the generated storage bindings object (`original-bindings.o`): without it
  the arm64e object is user ABI ("different arm64e ABI (user version 0) than earlier
  object files (kernel version 0)").
- `libfirehose_kernel.a`: the prebuilt fakeroot archive is arm64 and `ld` silently ignores
  it; it is now removed and rebuilt whenever `XNU_ARCH_STRING=arm64e`
  (`build-firehose.sh` xcodebuild `ARCHS`/`VALID_ARCHS` follow the arch).
- `libArmDTPlatform.a`, `libArmCpu.a`, `libNativeUfs.a`, `libPongPower.a` builders now
  take the target triple from `XNU_ARCH_STRING` (default arm64).
- `native_prelink.macho()` accepts arm64e subtype 2 (it is only reading the object).

### Fileset prelink: SUCCESS

`kits/XnuPrelink/emit_prelink.py` (updated to upstream main c9082c9) against the iPhone17,1
24A446 fileset kernelcache with the 14 roots, `--slide=-0x1000000 --allow-missing`:

- output `/root/12s-ios/out/kernel-prelinked-ios27.macho` **93 290 496 B** (MH_FILESET,
  page_size 4096), report `/root/12s-ios/out/kernel-prelinked-ios27.json`
- pairing: **7 651 / 21 692 functions**, 1 528 / 3 052 kext-facing targets named,
  conflicts: double-bind 179, vtable-correction 1
- `mapping_complete=false`, `loadable=false`: **280 unresolved references**, **1 308 kext
  functions bound to the `unixnu_fileset_unmapped` panic stub** (`--allow-missing`).
  Never booted on device.

The last emitter obstacle was `Expected one 32-byte corecrypto HMAC field`: the emitter
reseals a kernel-side `__fips_hmacs` section, but PONG builds with the prelinked crypto
bootstrap (22H374 config) and has no such section — that field belongs to Apple's
`kec.corecrypto`, which `seal_components()` reseals separately. The local XnuPrelink copy
now skips the kernel-side HMAC when the section is absent (reports `null`).

### Final image

- UFS raw-APFS gate: in the prelinked image `PongUfsBlock::start` is at
  `0xfffffff00b4555c4`; the `cbnz w0, +0x1c` after `bl _strcmp` at VA
  `0xfffffff00b4556c8` / file offset **0x44516c8** (encoding `350000e0`) → `nop`
  (`kernel-prelinked-ios27-ufs-nop.macho`, 93 290 496 B).
- payload: mcopy the NOP kernel into the ios27 `payload.img`
  `::/EFI/UniXNU/Payloads/kernel.macho` (in-image sha256 `37251f019b0b0757…`; 6.5 MB free).
- `C:\12s-ios\boot-ios27.img` 102 047 744 B, sha256
  `0b1abec99eb45963016ae958b7edcb74795ecde922b5f4baf3719689ce620044`: v4 header, same
  gzip shim kernel as boot-ufs.img (`57a2b186ec89`), ramdisk = the new payload.
- `C:\12s-ios\userdata-ios27.img` unchanged (27 433 893 888 B); rollback stays
  `boot-ufs.img` + `userdata-v3.img`.
- helper `scripts/boot-ios27.ps1` runs `fastboot boot boot-ios27.img` (RAM only).

## 2026-12-21 18:50 — first device boots: the kernel reaches arm_vm_init, hangs in pong_ram_init; the payload ADT was never finalized

`fastboot boot boot-ios27.img` was tried three times (after flashing `userdata-ios27.img`
with the v3 chunked script: 52 chunks, 7 min, OK):

- The UEFI shim shows its menu (title still said iPadOS 18.7.10 because the payload's
  `unixnu.toml` was the generic one), then the hand-off quadrants (green/yellow).
- The panel then shows the kernel's own **breadcrumb squares** (x=64, y=240+80*slot):
  `K60_FB_STAGE` in start.s (slots 0–4) and `unicorn_stage`/`unicorn_stage_vm` in
  arm_init.c / arm_vm_init.c (slots 5–13). The last visible square is **slot 8 = sky blue
  (0xFF00A5FF) "arm_vm_init entered"**; slot 9 (0xFF00FF7F, "pong_ram_init returned")
  never paints. **COM4 never enumerates** (waited 7 min; v3 got it after ~2 min).
- The UEFI `ParseKernel` path was simulated in Python against the prelinked image:
  filetype 12, subtype 2, entry == `__start` == member `com.apple.kernel` entry, member
  flags include MH_DYLIB_IN_CACHE, all 21 fileset entries covered by the root segments,
  span 0x58f8000 < 256 MB. So the shim's hand-off checks pass and `__start` runs.

### The iOS 27 payload was never finalized

`unixnu payload` writes the shared-converter ADT. The v3 flow had a post-step
(`scripts/finalize-pong-adt.py`, driven by `/tmp/refinalize.py`) that swaps in the ADT
from `scripts/make-pong-adt-ipados18.py`. The iOS 27 payload (built by the kernel CI)
never ran it, so its ADT (13 292 B) lacked **all** PONG board properties:

- `chosen`: `darwinboot-memory-ranges`, `pong-allocatable-ram`, `pong-audio-dma`,
  `root-matching`, `system-volume-auth-blob`, `boot-manifest-hash`, `boot-epoch`,
  `display-rotation`, `display-scale`, `pong-dsi-backlight`, manifest-properties …
- `arm-io/ufshc` `pong,ufs-hc-base`, `pong,ufs-spi`, `pong,smmu-*` …;
  `arm-io/pong-touch` (pins, spi/gcc/tlmm/cmd-db/rsc base, max-x/y), `arm-io/pong-buttons`,
  `buttons` node, `product` extra fields; also cpus were 8 nodes (`cpus=1` should give 1).

Ran the finalize for iOS 27:

```
python3 scripts/finalize-pong-adt.py --work-dir /root/12s-ios/out/ios27-work \
  --unique-chip-id 65731c29b3058889 \
  --volume-layout /mnt/c/12s-ios/ci-ios27/ci-volume-layout.json \
  --hardware-dtb .../device-tree/hardware.dtb \
  --ufs-probe --cpus 1 \
  --system-volume-auth-blob .../out/ipados18/system-volume-auth-blob.bin
```

→ ADT 14 856 B (same size as v3), `adt_sha256 6d32fbdb…`, payload `bc839ca8…`.

The payload's `unixnu.toml` args were the generic CI set too (no `-v`, no
`-enable_kprintf_spam`, no `k60_usblog=2 … pong_ramoops_dump=1 pong_panic_reset=1`, no
`pong_buttons=0 pong_gpu_pool_mib=256 pong_adreno_start=1`). They were replaced with the
`board.toml` `payload.kernel_args` set the finalize record carries (same text as the v3
payload's toml), the title changed to "Unicorn iPhone iOS 27.0.1", and `boot-ios27.img`
repacked (sha256 `8a26fe61…c14f4c`).

**Reboot 16:02:57 with the finalized ADT and `-v` args: still no COM4 (300 s), same
breadcrumb stop (no text on screen).** So the ADT fix was necessary but not sufficient.

### Next: the v3 diagnostics are back on

The 22H374 defconfig has `XNU_PONG_APFS_DEBUG=y`, `XNU_PONG_RAMOOPS_CONSOLE=y`,
`XNU_PONG_VOLATILE_PANIC_LOG=y`; the iOS 27 `trim` step had turned them **off** (the
layout is met by `-rename_section` now, not by switching these off). Restored to `y`
in the workflow and the optional `fileset-reference` step (which always fails on this
tree — no corecrypto archive) is `continue-on-error: true` now.
Run **50783462936** (dispatched 18:46) rebuilds the kernel with the v3 diagnostics.

## 2026-12-21 19:50 — binary-patch breadcrumb bisect: pong_ram_init DOES return; the hang is after slot 9

Run **50783462936** (diagnostics restored: APFS_DEBUG / RAMOOPS_CONSOLE / VOLATILE_PANIC_LOG = y)
finished green; its kernel (20 687 712 B) prelinked to 93 290 496 B the same way (same 7 651
functions, 1 528 targets, 280 unresolved, 1 308 stubs; gate still at file offset 0x44516c8).
Booted 19:10:57 — still no COM4 in 300 s.

To settle whether the last visible breadcrumb is slot 8 (sky blue) or slot 9 (spring green),
a **binary patch** was made on the prelinked image: the `mov w10, #0xff7f` at VA
`0xfffffff00ad910a0` (file offset 0x3d8d0a0, insn 0x529fefea) had its imm16 set to 0, so
the following `movk w10, #0xff00, lsl #16` produces **black** (0xFF000000) for slot 9.
`kernel-prelinked-ios27-diag-s9black.macho` → payload → boot-ios27.img sha256
`2d407324…81dfc0`, booted 19:28:25.

**The user reports a BLACK square appears at the bottom** → slot 9's paint code ran →
**`pong_ram_init(args)` returned**. The hang is in the rest of `arm_vm_init` after the
slot 9 breadcrumb, before the next marker (`unicorn_stage_vm(11, 0xFFFF7F00)` just before
`arm_vm_physmap_init`). That region (inside arm_vm_init, everything inlined) includes:
`early_random()`, the `pong_adreno_start=1` ZAP reservation block
(`PE_parse_boot_argn`), `kvtophys`, `alloc_ptpage`/`bzero` page-table allocation,
`init_ptpages(...)`, and the memory-size arithmetic after pong_ram_init.
`_arm_vm_physmap_init` / `unicorn_stage_vm` have no code symbols (inlined); the
slot 11–13 colour constants were not found by a capstone scan yet.

Earlier conclusion stands: the green/yellow quadrants are the UEFI hand-off picture and
the squares are the kernel's own breadcrumbs, not a ramoops-relocation fault (the old
0265 0xa7300000 change is not in this tree; PONG_RAMOOPS_PHYS_BASE is 0xa7000000 and the
series ends at 0264).

## 2026-12-21 23:10 — code-cave breadcrumb bisect: the hang is the 4 KiB `bzero` of the second page-table page

A binary-patch bisect (no CI rebuilds) walked from the slot 9 breadcrumb down to one call.
All patches are in the prelinked image (`kernel-prelinked-ios27-diag-*.macho`), applied via
`fastboot boot`, with each checkpoint painted as a 32x32 square by an assembled stub placed
in a zero cave at VA 0xfffffff00ad9a074 (keystone; stub saves x9-x14, paints, restores,
replays the displaced instruction, branches back):

| checkpoint | site (VA) | square | result |
| --- | --- | --- | --- |
| slot 9 recoloured black | 0xad910a0 imm16=0 | black, y=240+80*9 | **seen** → pong_ram_init returned |
| A | 0xad91374 (after `bl kvtophys`) | white, slot 20 | seen |
| B | 0xad91418 (after pong_adreno block) | red, slot 21 | seen |
| C | 0xad914c4 (after 2nd kvtophys) | cyan, slot 22 | seen |
| D | 0xad914d8 (after 1st bzero) | purple, slot 23 | seen |
| E | 0xad91580 (after 3rd kvtophys) | orange, slot 24 | seen |
| G | 0xad91588 (after `ldr x0,[x19]`, before `bl ___bzero`) | blue, slot 26 | seen |
| F | 0xad91594 (after the 2nd bzero) | spring green, slot 25 | **never** |
| F after NOPing that bzero | | | **seen** |

Also NOPed along the way with no change: `bl init_ptpages` at 0xad915e4 and 0xad91d20,
`bl arm_vm_prot_init` 0xad91bcc, and `bl early_random` replaced by `mov x0,#0`.
The pong_adreno_start boot arg was removed too (still hung before those patches).

So the hang is exactly the `bl ___bzero` at **0xad9158c**, with x0 = [x19] (the page just
returned by `alloc_ptpage(TRUE)` for `cpu_tte`), x1 = 0x1000. bzero.s (size 0x1000 > 128)
starts with 4x `stp x1,x1,[x0]` then `dc zva`; the first `stp` is the first store —
likely a fault, i.e. the page's VA is not mapped/writable at this point.

The first alloc (`invalid_tte`, also bzero'd at 0xad914d0) works. alloc_ptpage(TRUE) is
forced to dynamic (`map_static = FALSE` when no KTRR/CTRR/PV_CTRR) → `phystokv(avail_start)`
with avail_start = args->topOfKernelData = Address+Used and adds ARM_PGBYTES (0x1000) each.
Used = kernel span 0x58f8000 + args + ADT + ramdisk (payload 0x6000000) + trampoline
≈ 0xB8FC000 ⇒ the first page VA ≈ gVirtBase+Used = **0xfffffff00c8fc000** (exactly our
__BOOTDATA end), the failing second page is 0xfffffff00c8fd000. `ropagetable_begin ==
ropagetable_end` (0 size) here, so the static-pgtable workaround is not available.

Open: why is the page right after the image not mapped. The start.s bootstrap mapping
size is `x24 = memSize − (VM_KERNEL_LINK_ADDRESS − physBase)` with memSize = WindowSize
= 0x100000000 (ADT darwinboot-memory-size), which by my arithmetic comes out ~70 GiB and
would exhaust BOOTSTRAP_TABLE_SIZE — yet the boot reaches stage 8, so something in that
figure is still misread (physBase from the shim = AllocateWindow's Address, unknown).
Next would be to read the actual values (bit-code a checkpoint colour) or to shrink Used.

## 2026-12-22 02:45 — ROOT CAUSE of the green-screen hang: 64-byte `random-seed` vs xnu-12377's 256-byte request — kernel now boots

Method that finally worked (no colour reading): a **reset probe** — a keystone stub in a code cave
(VA 0xfffffff00ad9a074) that waits 6 s on `cntpct_el0` and issues PSCI `SYSTEM_RESET`
(`smc #0`, w0=0x84000009; the ADT says `psci-method=smc`). Placed at a call site it answers
"was this reached": the phone reboots into recovery (watch `adb devices`, not fastboot).
Control: plain kernel stays on the green screen. Results:

| probe site | reached? |
| --- | --- |
| 0xad9d0dc (start_first_cpu, stage 0) | yes (mechanism check) |
| 0xad91094 (after `pong_ram_init`, before slot 9) | **yes** |
| 0xad91300 (after `early_random`) | no |
| 0xad91588 / 0xad91594 (bzero#2 before/after) | no |

So the stop was between `pong_ram_init` and the return of `early_random()`. Diffing against the
working 11417 tree:

- 11417 `prng_random.c`: `n = PE_get_random_seed(seed, SEED_SIZE);` → 64 bytes.
- 12377: `BOOTLOADER_ENTROPY_REQUEST_SIZE = 4*SEED_SIZE` → **256 bytes**, and
  `bootseed_init_bootloader()` panics `("Expected %u seed bytes from bootloader, but got %u")`
  on less — before the console exists, so it looks like a hang.
- `scripts/make-pong-adt-ipados18.py` emitted `('random-seed', os.urandom(64))`.

Fix: the generator now emits **256 bytes** (repo commit 0dabcbb2). Locally: finalize re-run →
ADT 15 048 B with a 256-byte seed, mcopy'd into the payload; boot-ios27.img sha256
`3aaa2e43…52073` (diag kernel + UFS gate NOP, no probes).

**Boot 02:38:21: XNU verbose log on the panel** — `Darwin Kernel Version 25.5.0`,
`vm_page_bootstrap: 1202431 free pages`, `kernel_startup_initialize_upto[7…]`.
(`failed to find the interrupt-controller` / `cpu-debug-interface` also appear in the working
v3 log.) COM4 had not enumerated within 300 s at the time of writing; watching further.

## 2026-12-22 03:25 — boot stops in `kalloc_init`; cause traced to my own `-rename_section` of `__kalloc_type`/`__kalloc_var`

With the 256-byte seed the kernel prints up to
`kernel_startup_initialize_upto[7, rank 2]: …` and goes no further (screen; COM4 never
enumerates in 5 min). The log line is printed *before* the call, so the function that never
returns is the phase-7 rank-2 startup entry. The startup table (`__DATA_CONST,__init`,
24-byte `{subsystem, rank, func, arg}`, one symbol per entry `__startup_<SUB>_entry_<name>_<line>`)
was read from the prelinked image: phase 7 = ZALLOC, rank 2 = **`kalloc_init`** (the only one);
phase 8 starts with `ktrace_startup`.

`kalloc_init()` → `kalloc_type_view_init_fixed()/var()` locate XNU's own type views through
`section$start$__DATA_CONST$__kalloc_type` … `section$end$__DATA_CONST$__kalloc_var`
(`KALLOC_TYPE_SEGMENT`). To make the native `__DATA_CONST` fit the iPhone17,1 fileset room,
those two sections had been moved to `__DATA` with `-Wl,-rename_section` — so the kernel now
sees **zero** type views of its own (and in the fileset branch only kexts are walked).
All 21 fileset entries' Mach-O headers and section addresses were validated from the image
(0 problems), so the kext walk itself is not the fault.

Fix (repo commit 97695082): `KALLOC_TYPE_XNU_SEGMENT` — on PONG XNU reads its own
`__kalloc_type`/`__kalloc_var` bounds from `__DATA`, and the fileset walk uses that segment for
the `com.apple.kernel` member while kexts keep `__DATA_CONST`. (`bsd/dev/dtrace/sdt.c` still
looks for XNU's `__sdt` in `__DATA_CONST`: only XNU's own dtrace probes are affected.)

Run **50879501566** rebuilds the kernel with it; then prelink → NOP → payload → boot.

## 2026-12-22 19:55 — hang after `[7, rank 2]` located to the kalloc fileset walk; survey of other iOS 27 ports; fix in CI

### What the register dump says (real values, read off the panel with a clear-screen + vprintf panic hook)
`x0 = 0xfffffff00b463bb8` (inside `kalloc_type_view_parse`), `x26 = 0xfffffff0073ef7c0`
(the `LC_FILESET_ENTRY.vmaddr` of `com.apple.driver.AppleEffaceableStorage`, i.e. a kext header in root
`__PRELINK_TEXT`), `far = 0xfffffff00b2dfc80` (`getsectbynamefromheader+0x1c`, the `ldr w8,[x0,#0x10]`
that reads the kext header's `ncmds`), permission fault. The post-exception `pc` lands in `_intstack`
(`0xfffffff00c54bcd0`) because the fault is taken while running on the boot stack.

So the kernel dies in `kalloc_type_view_parse`'s **fileset branch**, walking the fileset entries in LC
order: the first three kext headers (below the kernel member's `__TEXT`) are read fine, the first one
above it (`0x73ef7c0`) faults. Patching that one call to return `NULL` (image-level test) lets the
kernel get past rank 2 (it then panics later; the panel console does not scroll so the text is lost).

### Not the cause (checked)
- The layout is the upstream XnuPrelink layout: native `__TEXT` at `0xfffffff007184000` inside root
  `__PRELINK_TEXT` (`0x700c000`, 0xdc4000), no `__TEXT_BOOT_EXEC`. houji (SM8650) has the identical
  `0x7184000` placement and boots to userland.
- BSS zero-fill: DarwinBoot zeroes `Used` = whole image incl. `__BOOTDATA` (`PlaceImage`), `__percpu`
  and the intstack pages are zero in the image.
- Boot args: the iOS 27 ports all run `use_contiguous_hint=0 -no_slto_panic kt_fixed_zones=120`
  (houji fixed its `arm_vm_prot_finalize` contiguous-hint assert by editing only the payload
  `unixnu.toml`). Added them to our payload (`kt=2` dropped, `serial=3`): **no change**, still rank 2.
- `real_avail_end` clamping in `arm_vm_page_granular_helper`: PONG `gPhysSize` = first bank (4 GiB
  window) so the KC range is not truncated.
- Source walk of `arm_vm_prot_init` for the fileset case: `__PRELINK_TEXT` whole = RWNX, kernel
  `__TEXT` = RNX, both EL1-readable; no negative-length gap call (guarded by the PLK sizes).

### Fix in flight
Source patch in the combined XNU patch (repo commit 4c6f33c5, CI run 51050767751): in the
fileset walk of `kalloc_type_view_parse`, `continue` for every member other than
`com.apple.kernel` (kext kalloc_type views keep the external size-class path). This is the
source-level version of the image test that got past rank 2. Root-cause candidates still open for the
kext-header permission: the L2-block "reincarnation" (`bzero` of the L3 table) in
`arm_vm_page_granular_helper` when a protected range starts off an L2 boundary, which can blank
neighbouring pages of the same L2 block.

### Survey (GitHub, 8 iOS 27 ports + XnuPrelink)
- No iOS 27 port patches `kalloc.c`; they pass kalloc_init with the stock fileset branch.
- Only documented kalloc_init blocker elsewhere: shennong's `kalloc_type_create_zones_fixed`
  zone-budget assert, fixed with `kt_fixed_zones=120` (we already had it).
- The user's own HakiOS repos (`hakios-unicorn*`, same phone) take a different route: a custom
  loader that signs the pointers itself and a NOUNDEFS arm64e kernel with no fileset at all; it
  reaches `bsd_init` in QEMU. Not usable as a drop-in fix here, but it confirms the fileset
  layout is the structural difference from the working iPadOS 18 (static prelink) boot.

## 2026-12-22 20:12 — the missing piece: Emilelu/UniXNU-mondrian's xnu-12377 arm64e/4K series (T0SZ_USER)

The reference SM8475 port **Emilelu/UniXNU-mondrian** (Redmi K60) carries a `patches/xnu-12377/`
series that our iPadOS-18-derived patch stack did not have. Checked against our tree:

| mondrian patch | what it does | in our tree before |
| --- | --- | --- |
| `0564-k60-sheng-27-bringup-part1` | `T0SZ_USER 17` for native-4K arm64e; `TCR_EL1_KVA_ENTRY` set in `arm_init` **before `arm_slide_rebase_and_sign_image`** and in `start.s` tramp; `native_user_pt_attr`; RT memory = write-combine on BCM2837 | **missing** |
| `0565-k60-sleh-pac-mask-user-t0sz` | sleh PAC poison mask uses `T0SZ_USER` | **missing** |
| `0566-k60-pmap-4k-user-tcr` | `pmap_apply_user_tcr()` and user pmap attr | **missing** |
| `0567-k60-arm-vm-init-user-tcr` | apply the user TCR after `set_mmu_ttb` | **missing** |
| `0574-k60-4k-bootstrap-capacity` | BOOTSTRAP_TABLE_SIZE x16 | present |
| `0543-k60-ios27-panel-console` | force stock text console under `-v` on iOS27 (no display driver) | variant present |

Why it matters here: 0564's comment says it all — *"arm64e user code expects pointer
authentication codes above bit 46 … a native 4K kernel gives user pmaps four-level tables with a
47-bit range … Final TTBR0 size before the first pointer is signed"*. Our kernel is arm64e on native
4K pages, so without it the TCR used while `arm_slide_rebase_and_sign_image` signs the startup-table
pointers differs from the runtime TCR, and the `blraa x8, x17` in `kernel_startup_initialize_upto`
that calls `kalloc_init` (rank 2) is exactly where the kernel dies.

Applied to the fuzz tree: 0565, 0566, 0567 cleanly; 0564 per-file (24 files applied; only the
`osfmk/kern/exception.c` sheng exception-ring diagnostics hunk skipped). Combined patch pushed as
`8a02caff` → CI run **51054125778**. Next: download, prelink, UFS-gate NOP, payload, boot.

## 2026-12-22 21:25 — T0SZ_USER fix from mondrian: kernel passes kalloc_init and reaches PE_init_iokit; next stop is a stale kext data pointer

CI run 51061402421 (commit 7bc7119c, mondrian 0564/0565/0566/0567 ported) is green after dropping
three 0564 hunks that referenced symbols of patches we do not carry (iokit_rpc.c/adreno grant,
kern_exit.c/sheng dmesg ring, ipc_kobject.c; vm_dyld_pager.c reverted too). Built kernel →
`/root/12s-ios/out/kernel-prelinked-ios27-t0sz-ufs-nop.macho`, boot-ios27.img sha `a031a2be…`.

**Boot 21:10: the kernel gets far past `[7, rank 2]`.** New panic (formatted, on the panel):

    Unexpected fault in kernel static region at pc 0xfffffff00b294124, lr 0xfffffff00b2940e4
    (OSMetaClass::postModLoad+0x310)
    x21 = 0xfffffff00da591d0   esr = 0x96000006   far = 0xfffffff00da591e0
    chain: PE_init_iokit → OSlibkernInit → OSRuntimeInitializeCPP → OSMetaClass::postModLoad
    x23 = skmem_region_lock+8, x25 = sOSMetaClassMeta, x26 = 0xfffffff00c893000

`ldr x21,[x21,#0x10]` walks the OSMetaClass list; x21 = `IOBlockStorageDevice::gMetaClass` at the
**old Apple-kernelcache address 0xfffffff00da591d0**, which is not mapped in our image (top VA
0xc8fc000). The prelinked image has exactly **3 slots** left with addresses beyond our image,
all in the kernel member's `__DATA_CONST` (`__auth_ptr`):
0xfffffff007dd0000 → gMetaClass(0xda591d0), 0xfffffff007dd0008 → `_ZTV20IOBlockStorageDevice`
(0xcb7c810), 0xfffffff007e9baf8 → gMetaClass again. The native kernel carries them as absolute
symbols (`A` in llvm-nm), i.e. unresolved externals to the retained IOStorageFamily kext that the
prelink emitter did not bind (its 24A446 fixture hash 38e6d9fa does not match our kernelcache
fa07057b; the source has no other mention of IOBlockStorageDevice).

**Next**: bind those three kernel→kext data references (find the real gMetaClass/vtable addresses
in the retained IOStorageFamily kext, or teach the emitter/fixture to name them) and retry.
