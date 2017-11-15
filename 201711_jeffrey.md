


2017-11
---

|日|一|二|三|四|五|六|
|---|---|---|---|---|---|---|
| | | |[01](20171101_jeffrey)|[02](20171102_jeffrey)|[03](20171103_jeffrey)|-|
|-|[06](20171106_jeffrey)|[07](20171107_jeffrey)|[08](20171108_jeffrey)|[09](20171109_jeffrey)|[10](20171110_jeffrey)|-|
|-|-|[14](20171114_jeffrey)|[15](20171115_jeffrey)|[16](20171116_jeffrey)|[17](20171117_jeffrey)|-|

---

- 20171101
  - ariel 不知道設定了什麼 mac address 導致系統初始化失敗
  - 先把 eMMC 需要的兩個 profiles 先建起來
  - 可以透過 no_good 來切換 dual image a 和 b
- 20171102
  - `base_fs` + `customer_fs` = `deploy_fs`
  - 為了 eMMC 與 NAND Flash 在 rootfs 的差異化開始修改
  - eMMC 與 NAND Flash 初步的並存
  - fix mantis issue 552: Firmware Upgrade progress bar become abnormal after time sync.
- 20171103
  - eMMC 的 uboot 相關的 default env 設定
  - eMMC 的 `rc.local` 並沒有需要再額外呼叫像 `uboot_env.sh` 這樣的 script 去額外設定一些 uboot env
  - eMMC 的進度暫時告一段落, 後續還有
    - image generation for firmware upgrade
    - firmware upgrade process
    - default hw_mcsv

---

- 20171106
  -  vlan 的 web page
- 20171107
  - prevent duplicate 'Subnet' setting among all 'Tag Base' VLAN setting except 'NONE' Subnet
  - 修正了 rip 的模組
- 20171108
  - refactoring the 'VLAN Subnet' web page
    - rename to 'Subnet'
    - entry of 'Subnet' from 'NET2', 'NET3'... to 'NET8'
  - web ui 繪圖的需求 survey
- 20171109
  - 依據各 icos module 的 compile flag 來整理 webcgi 的 makefile
  - 先上一份有支援 `Angular Chart` 的 code 方便後續作業
- 20171110
  - 參考 ariel 的 LTE Usage Display
  - menu 先定版
  - 幫忙回一下 nautilus 對於 RIP 的疑問

---

- 20171114
- 20171115
- 20171116
- 20171117





