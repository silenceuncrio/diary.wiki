


2018-07
---

|日|一|二|三|四|五|六|
|---|---|---|---|---|---|---|
| |[01](20190701_jeffrey)|[02](20190702_jeffrey)|[03](20190703_jeffrey)|[04](20190704_jeffrey)|[05](20190705_jeffrey)|-|
|-|[08](20190708_jeffrey)|[09](20190709_jeffrey)|[10](20190710_jeffrey)|[11](20190711_jeffrey)|[12](20190712_jeffrey)|-|
|-|[15](20190715_jeffrey)|[16](20190716_jeffrey)|[17](20190717_jeffrey)|[18](20190718_jeffrey)|[19](20190719_jeffrey)|-|
|-|[22](20190722_jeffrey)|[23](20190723_jeffrey)|[24](20190724_jeffrey)|[25](20190725_jeffrey)|[26](20190726_jeffrey)|-|
|-|[29](20190729_jeffrey)|[30](20190730_jeffrey)|[31](20190731_jeffrey)| | | |



- 01
  - M360P - bad block
- 02
  - M360P - hotfix/v1.03-patch - fix bad block problem
  - M330 - feature/lighttpd
    - 'Service > SNMP'
    - 'Service > TR069'
    - 'Service > Dynamic DNS'
    - 'Service > VRRP'
    - 'Service > MQTT'
    - 'Service > UPnP'
    - 'Service > SMTP'
    - 'Service > IP Alias'
    - 'Management > Identification'
    - 'Management > Administration'
    - 'Management > SSH'
- 03
  - M330 - feature/lighttpd - 'Management > Firmware'
    - 'Management > Configuartion'
    - 'Management > Load Factory'
    - 'Management > Restart'
    - 'Management > Schedule Reboot'
- 04
  - M300 - feature/web_ui_intro - web introduction: 03
  - M330 - develop - sometimes progress bar stop at 99% while firmware upgrade at web ui
  - M330 - feature/lighttpd - replace the iweb with lighttpd at icos web module
- 05
  - M360 - feature/lighttpd - use lighttpd to replace the current web server iweb(mongoose)
- 08
  - M360P - feature/lighttpd
    - finish all web ui and related CGI
  - M330 - develop - Merge branch 'feature/lighttpd' into develop
  - M360P - develop - Merge branch 'feature/lighttpd' into develop
  - M360P - develop - no more nginx package
- 09
  - 解析目前 HTTPS 用來建 key 的 /usr/sbin/icos/web_x509_lighttpd.sh
- 10
  - M330 - feature/wifi_sta
- 11
  - M300 - develop - use UBIFS file system image in mfgtools
- 12
  - M300 - develop - multiple upload files through web
- 15
  - M330 - develop - add 'LTE > USSD' web page
  - M300 - survey - Layer 2 Encapsulation over GRE (L2oGRE)
  - M330 - develop - wanst.apply() need the information about the dns_static.apply()
  - M300 - develop - wanst.apply() need the information about the dns_static.apply()
- 16
  - M300 - develop - offer CGI for batch upload used by openvpn
- 17
  - M360P - develop - add 'IP Address Selection' field at 'Service > Dynamic DNS' web page
  - M330 - develop - CLI - remove 'mgmt production'
  - M330 - develop - remove 'COM 2' option from 'COM Port' field at 'LTE > GPS Config' web page
  - M330 - develop - chmod the following scrips to 755
  - M330 - develop - remove 'COM Port' field at 'LTE > GPS Config' web page
- 18
  - M330 - release/v0.05 - add 'WAN > Health Check' page
  - M330 - release/v0.05 - use compile option 'PROSRC_DNS' to compile in/out the 'WAN > Health Check' function
  - M330 - release/v0.05 - add the online manual for 'WAN > Health Check'
  - M330 - release/v0.05 - remove wording '(Ethernet > WAN WiFi > LTE)' from the hint at 'WAN > Health Check'
- 19
- 22
  - M330[develop] - add 'Management > FOTA' web page: finished
  - M330[develop] - add fota status at 'Management > Identification' web page while PROSRC_FOTAD defined
  - M300[feature/hinet_evaluate] - add profile for feature/hinet_evaluate
- 23
  - M330[develop] - at 'WAN > WiFi STA': add Scan Table
  - M330[release/v0.05] - correct the `api/login` handler because some profile with user/pass = admin/<empty>
  - M300[develop] - correct the `api/login` handler because some profile with user/pass = admin/<empty>
  - M360[develop] - correct the `api/login` handler because some profile with user/pass = admin/<empty>
- 24
  - M330[release/v0.05] - add online manual: LTE > USSD
  - M300[feature/hinet_evaluate] - add icos module MODULE_GRE_2G: support 2 GRE tunnels
  - M300[feature/hinet_evaluate] - add CGI for icos module MODULE_GRE_2G
  - M300[feature/hinet_evaluate] - add 'VPN > GRE' page: first step
  - M300[feature/hinet_evaluate] - finish 'VPN > GRE' page
- 25
  - M300[feature/hinet_evaluate] - copy the content of the profile from 4_CTCU to 18_HINET_EVALUATE
  - M300[develop] - Merge branch 'feature/hinet_evaluate' into develop
  - M300[develop] - at all profiles: for GRE
  - M330[release/v0.05] - improve the firmware upgrade via HTTP/HTTPS
  - M300[develop] - update the GRE connection number at 'Status' page
  - M330[release/v0.05] - add 'active-image' field at cli path 'mgmt info list'
- 26
  - 遇到 `## Error: "bootcmd_v1.3" not defined` 的問題的客戶
    - 已經透過 anydesk 以及 email 協助處理完畢
- 29
  - M300[develop] - turn on 'PROSRC_CUSTOMIZE' for customizing 'Logo' and 'CFile' at some profiles
  - M300[develop] - improve the firmware upgrade via HTTP/HTTPS
- 30
  - M330[develop] - at 'IP Routing > OSPF', add the maxlength validator to the 'key' field
  - M330[develop] - at 'IP Routing > OSPF', add the min and max validator to the 'Cost' field
  - M330[hotfix/v0.05] - indicate the firmware uploading finish at the end of firmware upgrade
- 31
  - M330[develop] - use absolute path '/usr/sbin/ip' and '/sbin/ifconfig' at 'RouteStatus.sh'
  - M330[develop] - at 'IP Routing > RIP', add the maxlength validator to the 'key' field
  - M330[develop] - at 'IP Routing > RIP', add the min and max validator to the 'Key ID' field
  - M330[develop] - at 'IP Routing > OSPF', add the min and max validator to the 'Key ID' field
  - M330[release/v0.06] - implement multi-user for web ui
  - M300[develop] - add 'WAN > Health Check' page





