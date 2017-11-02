
2017-10
---
|日|一|二|三|四|五|六|
|---|---|---|---|---|---|---|
|-|[02](20171002_jeffrey)|[03](20171003_jeffrey)|-|[05](20171005_jeffrey)|[06](20171006_jeffrey)|-|
|-|-|-|[11](20171011_jeffrey)|-|[13](20171013_jeffrey)|-|
|-|[16](20171016_jeffrey)|[17](20171017_jeffrey)|[18](20171018_jeffrey)|[19](20171019_jeffrey)|[20](20171020_jeffrey)|-|
|-|[23](20171023_jeffrey)|[24](20171024_jeffrey)|[25](20171025_jeffrey)|[26](20171026_jeffrey)|[27](20171027_jeffrey)|-|
|-|[30](20171030_jeffrey)|[31](20171031_jeffrey)| | | | |



- 20171023
  - OSPF 暫停
  - emmc 繼續
  - review 之前的努力
  - /etc/rc.local
  - mksdcard.sh.tar
- 20171024
  - uboot env
  - bootcmd
  - 4GB emmc 初步 partition 規劃
  - sfdisk 突破 4 個 partition 的技巧
- 20171025
  -  ucl2.xml
  - uboot 只認得 4 個 partition
  - linux 也只認得 4 個 partition
  - 4 個 partition 的 dual image 規劃
  - 再從 mksdcard.sh 出發
  - 修改 ucl2.xml
  - dual image a 和 b 均可開機
  - eMMC 用的 `/etc/fw_env.config`
- 20171026
  - rc.local 繼續前進
  - hw_mcsv 和 serialno 的 init bug
  - log 寫入沒問題
  - web page 開起來了
  - 靈異現象 - mmcroot 的值又跑回來了
  - 該死的 `setenv("mmcroot", mmcblk)` 會在 uboot init 時去寫 mmcroot 的值
- 20171027





