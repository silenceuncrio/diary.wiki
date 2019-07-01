


2018-06
---

|日|一|二|三|四|五|六|
|---|---|---|---|---|---|---|
| | | | | | |-|
|-|[03](20190603_jeffrey)|[04](20190604_jeffrey)|[05](20190605_jeffrey)|[06](20190606_jeffrey)|-|-|
|-|-|[11](20190611_jeffrey)|[12](20190612_jeffrey)|[13](20190613_jeffrey)|[14](20190614_jeffrey)|-|
|-|[17](20190617_jeffrey)|[18](20190618_jeffrey)|[19](20190619_jeffrey)|[20](20190620_jeffrey)|-|-|
|-|-|[25](20190625_jeffrey)|[26](20190626_jeffrey)|[27](20190627_jeffrey)|[28](20190628_jeffrey)|-|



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
- 11
  - M300
    - solve the problem about the icos module zebra init fail as following:
    - change a way to display the signal image at top banner:
      - sometimes the 'signal' parameter at 'vm.get_signal_img(signal)' will be 'undefined'
      - current solution is that do not use function call at view template
  - M330
    - change a way to display the signal image at top banner:
      - sometimes the 'signal' parameter at 'vm.get_signal_img(signal)' will be 'undefined'
      - current solution is that do not use function call at view template
- 12
  - M300
    - start a wiki for web ui training
    - git flow feature publish for `feature/lighttpd`
- 13
  - M300
    - ready for replace the iweb with lighttpd
      - init MODULE_WEB at moduleInitAry[]
      - send ICOS_BOOTINIT_DONE to MODULE_WEB
      - Do not start the iweb when did = DID_HTTPD
      - remove starting_once related logic
      - no more invoke daemon_event()
- 14
  - M300
    - replace the iweb with lighttpd at icos web module
      - use web_x509_lighttpd.sh instead of web_x509.sh
        - the arg for openssl command options `-keyout` and `-out` are different for iweb
          - iweb_key.pem for `-keyout`
          - iweb_cert.pem for `-out`
        - but the arg for openssl command options `-keyout` and `-out` are the same for lighttpd
          - lighttpd.pem for `-keyout` and `-out`
        - prepare the x509 certificate at RAM first then move it to the NANDFLASH
      - use `-D` command option to tell lighttpd don't go to background
        - or after ICOS_ProcLaunch(), proc_msg_cb will be a problem
      - before launch the lighttpd, prepare the configuraion for it base on icos web configuraion
      - keep the same 2 daemon control but only use the daemon with id DID_HTTPS
        - one lighttpd process can serve HTTP and HTTPS at the same time
        - keep the same 2 daemon control at icos module save the implementing time
- 17
  - M300 - feature/web_ui_intro
    - web introduction 01
- 18
  - M300 - feature/lighttpd
    - our lighttpd support IPv6 now
  - M300 - feature/web_ui_intro
    - web introduction 02
  - M300 - release/v2.00
    - change wording `ETH First` to `Auto` at
  - M330 - release/v0.03
    - change wording "LTE APN1 DNS" to "WAN DNS" at status page
    - change wording `Auto (ETH -> LTE)` to `Auto`
    - display the operator name without according to the value of vm.top.lte_cur_proto_state
- 19
  - M330 - feature/lighttpd
    - use lighttpd to replace the current web server iweb(mongoose)
- 20
  - M330 - feature/lighttpd
    - session management, login, logout and access filter
- 25
  - M300 - release/v2.00
    - scroll to top at each time a angularjs route change
    - health check
  - M330 - release/v0.04
    - scroll to top at each time a angularjs route change
    - turn on the PROSRC_SCHEDULE_REBOOT at profiles for CTCU/0_CTCU and CTCU/1_CTCU_WIFI
  - M330 - feature/lighttpd
    - 'LAN > VLAN'
    - 'LAN > Subnet'
    - 'IP Routing > Static Route'
    - 'IP Routing > RIP'
    - 'IP Routing > OSPF'
    - 'IP Routing > BGP'
    - 'VPN > Open VPN'
    - 'VPN > IPSec'
    - 'VPN > GRE'
    - 'VPN > PPTP Server'
  - M360 - develop
    - scroll to top at each time a angularjs route change
- 26
  - M330 - feature/lighttpd
    - 'VPN > L2TP'
  - M360
    - bad block
- 27
  - M360
    - bad block
- 28
  - M360
    - bad block





