


2018-05
---

|日|一|二|三|四|五|六|
|---|---|---|---|---|---|---|
|-|-|-|-|[02](20190502_jeffrey)|[03](20190503_jeffrey)|-|
|-|[06](20190506_jeffrey)|[07](20190507_jeffrey)|[08](20190508_jeffrey)|[09](20190509_jeffrey)|[10](20190510_jeffrey)|-|
|-|[13](20190513_jeffrey)|[14](20190514_jeffrey)|[15](20190515_jeffrey)|[16](20190516_jeffrey)|[17](20190517_jeffrey)|-|
|-|[20](20190520_jeffrey)|[21](20190521_jeffrey)|[22](20190522_jeffrey)|[23](20190523_jeffrey)|[24](20190524_jeffrey)|-|



- 2
  - [M300]solve issue 0000506: M30TG, save the new password compelete via setup wizard but it can't activy
  - [M330]add 'WAN/LAN2 Port Function' field at 'System > Ethernet Ports' web page
  - [M330]fix issue - 0000461: user can't apply anything in "Time and Date"
- 3
  - [M300]feature/lighttpd
    - now tiny.fcgi can use the same libcgi library as previous webcgi
  - [M300]solve issue 0000510: [Wizard] change password , but login new password fail
  - [M300]solve issue 0000512: [Login] Login wrong password, it will hang up
  - [M300]solve issue 0000513: [Wizard] changr time zone, but reboot finished, time zone is still old
  - [M300]solve issue 0000511: [Wizard] change LAN IP and range, it will hang up
- 6
  - M300 feature/lighttpd
    - 之前 cgi 使用的 jweb api 可以繼續使用
    - 不過有些地方需要修改
      - at FCGI_Accept() while loop, use FCGI_Finish() to replace exit()
      - do not use cgiSetType() and cgiHeader() offered from libcgi, or nothing output
  - [M330]customize the web ui for customer CTCU with BRAND_ID 12
- 7
  - M300 feature/lighttpd
    - porting status.cgi
      - cgi - /cgi-bin/status.cgi?act=status
      - fcgi - /fcgi-bin/iweb.fcgi?app=status?act=status
    - use lighttpd url rewrites to rewrite cgi-related request to fcgi-related request, for ex.
      - before rewrite: REQUEST_URI="/cgi-bin/status.cgi?act=status"
      - after rewrite:  REQUEST_URI="/fcgi-bin/iweb.fcgi?app=status&act=status"
    - porting sntp.cgi
      - cgi - /cgi-bin/status.cgi?act=status
      - fcgi - /fcgi-bin/iweb.fcgi?app=status?act=status
- 8
  - M300 feature/lighttpd
    - porting /api/ahoAmI
      - cgi - /api/whoAmI?uuid=xxx
      - fcgi = /fcgi-bin/iweb.fcgi?app=api&act=whoAmI
    - use cgi_init_values() to get cookie into jweb.in.session;
    - then whoAmI() can according to this value to responce as previous iweb
- 9
  - M300 feature/lighttpd
    - implement the basic access control for app=sntp:
      - act=help
        - ATTVAL_SYSTEM_LEVEL1(guest)
      - act=config
        - ATTVAL_SYSTEM_LEVEL2(normal user)
    - let `/api/whoAmI?uuid=0.xxxx` and `/api/login` apply the same rule of "URL rewrite"
- 10
  - M300 feature/lighttpd
    - issue - 500 - Internal Server Error
- 13
  - [M300 - https unstable] give up on fastcgi soluvtion with lighttpd; use cgi solution
    - 500 - Internal Server Error
    - no time to find out the problem
  - [M300 - https unstable] use url rewirte to rewrite '/api/whoAmI?uuid=0.xxxx' to '/cgi-bin/api.cgi?act=whoAmI'
    - implement '/cgi-bin/api.cgi?act=whoAmI'
      - always reply "{ "name": "guest", "level": 0 }"
    - add jweb.out.json.whoAmI()
  - [M300 - https unstable] according to the session for authorization
- 14
  - [M300 - https unstable] 
    - offer jweb.access.filter for multi-user with different level
      - TBD: find user in session information and get the user level
    - sntp.cgi use jweb.access.filter() for testing
    - implement /cgi-bin/api.cgi?act=login
      - TBD: create session
      - TBD: set cookie
  - [M330 - schedule reboot]
    - porting from M300
- 15
  - [M330 - schedule reboot]
    - testing
    - online manual
- 16
  - M360 - web ui
    - do not search neighbor PCIs again after 'Save for bootup locked'
    - remove 'Locked PCIs' tab
    - change wording 'Saved Locked PCIs' to 'Saved Locked PCI'
    - change hint
    - add a hint for 'LTE Net Mode' at 'LTE > Dual APN' page
- 17



















