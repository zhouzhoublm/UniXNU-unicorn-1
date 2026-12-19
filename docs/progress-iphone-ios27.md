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