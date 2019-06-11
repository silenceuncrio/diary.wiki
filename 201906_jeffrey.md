


2018-06
---

|日|一|二|三|四|五|六|
|---|---|---|---|---|---|---|
| | | | | | |-|
|-|[03](20190603_jeffrey)|[04](20190604_jeffrey)|[05](20190605_jeffrey)|[06](20190606_jeffrey)|-|-|
|-|[10](20190610_jeffrey)|[11](20190611_jeffrey)|[12](20190612_jeffrey)|[13](20190613_jeffrey)|[14](20190614_jeffrey)|



-3
  - M330
    - LTE mode: Bridge Only, Router Only
  - M300 - feature/lighttpd
    - offer CGI for upload
    - openvpnUpload - POST /cgi-bin/api/cgi?act=openvpnUpload
    - ipsecUpload - POST /cgi-bin/api/cgi?act=ipsecUpload
    - brandTopPngUpload - POST /cgi-bin/api/cgi?act=brandTopPngUpload
    - customerFileUpload - POST /cgi-bin/api/cgi?act=customerFileUpload
-4
  - M330
    - fix issue - 0000546: there should be no "Hardware Version" in Identification
    - fix issue - 0000542: HTTPS key file
  - M360
    - add 'Management > Schedule Reboot'
-5
  - M300 - feature/lighttpd
    - offer the following CGI
      - /cgi-bin/api.cgi?act=DO_ON
      - /cgi-bin/api.cgi?act=DO_OFF
      - /cgi-bin/api.cgi?act=DO_PULSE
      - /cgi-bin/api.cgi?act=RESTORE_DO_ALARM





