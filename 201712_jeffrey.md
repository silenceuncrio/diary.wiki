


2017-12
---

|日|一|二|三|四|五|六|
|---|---|---|---|---|---|---|
| | | | | |[01](20171201_jeffrey)|-|
|-|[04](20171204_jeffrey)|[05](20171205_jeffrey)|[06](20171206_jeffrey)|[07](20171207_jeffrey)|[08](20171208_jeffrey)|-|
|-|-                     |[12](20171212_jeffrey)|[13](20171213_jeffrey)|[14](20171214_jeffrey)|[15](20171215_jeffrey)|-|
|-|[18](20171218_jeffrey)|[19](20171219_jeffrey)|[20](20171220_jeffrey)|[21](20171221_jeffrey)|[22](20171222_jeffrey)|-|
|-|[25](20171225_jeffrey)|[26](20171226_jeffrey)|[27](20171227_jeffrey)|[28](20171228_jeffrey)|[29](20171229_jeffrey)|-|
|-|                      |                      |                      |                      |                      | |

---

- 20171201
  - 再補充一下 proposal - eMMC Storage Memory
  - M300 周會
  - emmc 機種的 model name 定案了
  - code control by PROSRC_BRCTL_LAN2:
    - status: hide 'WAN Ethernet'
---

- 20171204
  - 繼續 OSPF 進度
  - 確定能在 lan 端使用 Wireshark 抓到 OSPF packet
  - 之前自己的 implementing 對 ospf 的 configuration 有所誤解
    - 決定只要是 no 開頭的 OSPF command 都不用
  - enable the OSPF compile flag
  - fix some OSPF configuration file error
  - add a `ACCEPT` rule for RIP and OSPF in chain `APP_IN`
  - 終於看到除了 Hello Packet (1) 之外的 packet 了
  - add the debug command to help debug the OSPF
  - 讓 OSPF 的 web page 多一些描述好讓使用者知道自己在設定什麼東西
    - more user friendly the OSPF web page
    - show 'Redistribute OSPF routes' option in RIP web page
- 20171205
  - emmc 版本要準備給 morris 拿去做環溫測試了
  - let the mfgtool support up to 4 device at same time
  - fix mantis issue 597: GPS sync time did not hide from "Manual" mode
  - update wiki 上的 proposal - OSPF
  - fix mantis issue 589: [RIP] add same interface RIP
  - prevent 'the duplicate interface name' and 'the duplicate prefix ip address'
  - 從 morris 那邊整理了一個搭載 eMMC 的 M300 讓 borchen 拿回去做測試
- 20171206
  - 幫忙設計一下 CXR 的 logo 在 banner 上的呈現
  - prepare the customization for cxr
  - according CID to handle the customization: CXR added - CID: 070
  - CXR 已經確認了我們對於他們的 logo 在 banner 上的呈現
- 20171207
  - update wiki 上的 proposal - OSPF
- 20171208
  - add new field 'SIM Priority' at 'Dual SIM' web page
  - add 'SMS Action' sub configuration at 'SMS' web page

---

- 20171212
  - change the order of the tabs in 'SMS' web page
  - change the order of the actions' lable at 'SMS' web page
  - image types support the mfgtools
  - 準備 proposal - Manufacturing Tool
- 20171213
  - memory leaking
    - 昨天的 V1.59 和 V1.61 放了一個晚上都沒看到吃記憶體的現象
    - 一樣的測試方式從 V1.61 往後追
    - 下班前準備跨夜的 memory leak 測試
  - 持續擴充內容 - Manufacturing Tool
  - 今年的健康檢查自費項目還是保留基本的 A + B 就是血液方面的加項
- 20171214
  - memory leaking
    - 看一下昨天下班前跨夜的 memory leak 測試
    - memory leak 的調查調整一下方向
    - 停止調查 後續由 aaron 負責
  - 繼續擴充內容 - Manufacturing Tool
- 20171215
  - 整理一下 proposal - Manufacturing Tool
  - for customer 'CTCU': add profiles for 'eMMC' storage memory
  - let git ignores some local files

---

- 20171218
  - add the web ui for 'SNAT'
  - add 'BGP' function
  - enable the 'BGP' function on all customer-profiles
  - remove the previous mfgtools image when generate it
  - change a way to stop/start the bgpd
  - change a way to stop/start the zebra, ripd and ospfd
- 20171219
  - 寫 BGP 的 proposal
  - add a match rule for accessing the BGP packet for wan interface
  - now the RIP and OSPF support the 'Redistribute BGP routes' feature
- 20171220
  - 回憶一下 posix message queue
  - 來作 Azuretec web integration
  - rename azWlanModule
  - Azuretec web integration:
    - add menu
    - add 'status' page
    - add 'information' page
    - add az_info.cgi
    - add az_system.cgi
- 20171221
  - 繼續 Azuretec web integration
  - Azuretec web integration:
    - rename the menu group name from 'Azuretec' to 'Wi-Fi Board'
    - move the menu group 'Wi-Fi Board'
    - change style of 'Information' page
    - change style of 'Status' page
    - add 'System' page
    - add 'Network' page
    - add 'Wireless' page
  - sync multi-language files
- 20171222
  - 再補一下 BGP 的 proposal 內容
  - turn on 'PROSRC_OSPF_2G' compile flag in 'LITE' device
  - move 'NAT' feature from menu group 'LAN' to menu group 'Service'
  - Azuretec web integration:
    - rename the menu group name from 'Wi-Fi Board' to 'Radio'
    - move the menu group 'Radio'

---

- 20171225
  - add 'IP Alias' function
  - 準備 IP Alias 的 proposal
- 20171226
  - modify kernel configuration - "IP: GRE tunnels over IP"
  - change the default 'hw_mcsv':
  - 邊整理 GRE tunnels over IP proposal 邊理解該功能
  - add 'PROSRC_GRE' compile flag for GRE function
  - add MODULE_GRE icos module
- 20171227
  - add GRE web page
  - implement the apply function of MODULE_GRE icos module
  - update jeffrey part to release note
  - add a `ACCEPT` rule for GRE in chain `APP_IN`
  - the 'top.html' will be made by 'top.html.src' according the following compile flag
  - change the css of customer 'ctcu' and 'scr'
  - (Azuretec) Combine ICON tool+CFile tool into one tool for production
- 20171228
  - (Azuretec) Combine ICON tool+CFile tool into one tool for production
  - Implement the 'Dealer Customization' function only for our dealer customer
  - Dealer Customization 的 proposal 也準備好了
- 20171229
  - if the verstin of factory config is newer than the saved one in memory storage, use the factory one
  - the 'top.html' will be made by 'top.html.src' according the following compile flag
  - 新增工作 VPN: PPTP





