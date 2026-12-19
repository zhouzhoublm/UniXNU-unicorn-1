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
