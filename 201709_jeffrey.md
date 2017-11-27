
2017-09
---
|日|一|二|三|四|五|六|
|---|---|---|---|---|---|---|
| | | | | |[01](20170901_jeffrey)|-|
|-|[04](20170904_jeffrey)|-|[06](20170906_jeffrey)|[07](20170907_jeffrey)|[08](20170908_jeffrey)|-|
|-|[11](20170911_jeffrey)|[12](20170912_jeffrey)|[13](20170913_jeffrey)|[14](20170914_jeffrey)|[15](20170915_jeffrey)|-|
|-|[18](20170918_jeffrey)|[19](20170919_jeffrey)|[20](20170920_jeffrey)|[21](20170921_jeffrey)|[22](20170922_jeffrey)|-|
|-|[25](20170925_jeffrey)|[26](20170926_jeffrey)|[27](20170927_jeffrey)|[28](20170928_jeffrey)|[29](20170929_jeffrey)| | |

---

- 20170901
  - 繼續 ospf - RFC 2328 - OSPF Version 2

---

- 20170904
  - review RFC 2328 - OSPF Version 2
- 20170906
  - Improve the 'Firmware' web page
    - after firmware upgrade succeeded, keep sending dummy request to prevent session timeout
    - after firmware upgrade succeeded, even user refresh the web page or re-login, the firmware page still remind the user to reboot the device
  - 直接來看 quagga 提供的 OSPF 範例吧
- 20170907
  - Fix mantis issue 502: We need a way to prevent FirmwareUpgrade.sh be called again while it is busy
  - 'OSPF' ICOS module implementing
    - let the proscend 'make menuconfig' recognize it
  - 'OSPF' ICOS module implementing
    - add 'MODULE_OSPF' into moduleInitAry[]
    - add ospfModule
    - add factory default configuration
    - in ospfModule._notify
      - PRO_EVENT 'ICOS_UCAST_MODULE_APPLY' not implement yet
- 20170908
  - 下禮拜五之前先以 planet 為優先
  - Add 'UPnP' feature at Web UI: Service/UPnP

---

- 20170911
  - According to 'PROSRC_GNSS' to display the 'GPS Config' function
- 20170912
  - 'OSPF_2G' ICOS module implementing
    - let the proscend 'make menuconfig' recognize it
- 20170913
  - 陪產假
- 20170914
  - 陪產假
  - 女兒生日
- 20170915
  - 陪產假

---

- 20170918
  - 陪產假
- 20170919
  - 陪產假
- 20170920
  - M300 新版子 來囉 - CTCU: -40 ~ 85 C task 優先處理
  - 幫忙準備 09-25 V1.58 的 mfgtool 版本
  - CTC: -40 ~ 85 C 開工
  - 我們目前都是在 M300 source code 根目錄下執行 source proenv.sh
- 20170921
  - 盤一下可利用的過去筆記
  - 追一下 core-image-minimal 這個 recipe
- 20170922
  - focus 在 mfgtool





