


2018-02
---

|日|一|二|三|四|五|六|
|---|---|---|---|---|---|---|
| | | | |[01](20180201_jeffrey)|[02](20180202_jeffrey)|-|
|-|[05](20180205_jeffrey)|-|[07](20180207_jeffrey)|[08](20180208_jeffrey)|[09](20180209_jeffrey)|-|
|-|[12](20180212_jeffrey)|[13](20180213_jeffrey)|-|-|-|-|
|-|-|-|[21](20180221_jeffrey)|[22](20180222_jeffrey)|[23](20180223_jeffrey)|-|
|-|-|-|-| | | |

---

- 20180201
  - now we can use firmware upgrade from our web ui
    - 'M360-P-<date code>.img' is for web ui (include MCSV check)
    - sysupgrade is for uboot (internal use)
  - sysupgrade 的 -n - do not save configuration over reflash
  - now we can keep the user's configuration
- 20180202
  - give 'ICOS_Apply()' the 'sync()' ability
    - remove the sync() from web cgi
    - SysCopyFile() have the 'sync()' ability but not every icos module use it
---

- 20180205
  - trace linux mtd driver
- 20180207
  - before fork and exec 'sysupgrade' to upgrade the firmware, touch '/tmp/failsafe' first
  - modify web page:
    - remove 'SIM Card' field from 'Status' page
    - remove 'Connect Retry Number' field from 'Dual APN' page
- 20180208
  - 對於 linux kernel 的 trace 目前有些小心得
- 20180209
  - change field lable 'WAN' to 'LAN 4' while product profile 'LITE' applied

---

- 20180212
- 20180213

---





