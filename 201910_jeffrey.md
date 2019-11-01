


2019-10
---

|日|一|二|三|四|五|六|
|---|---|---|---|---|---|---|
| | |[01](20191001_jeffrey)|[02](20191002_jeffrey)|[03](20191003_jeffrey)|[04](20191004_jeffrey)|-|
|-|[07](20191007_jeffrey)|[08](20191008_jeffrey)|[09](20191009_jeffrey)|-|-|-|
|-|[14](20191014_jeffrey)|[15](20191015_jeffrey)|[16](20191016_jeffrey)|[17](20191017_jeffrey)|[18](20191018_jeffrey)|-|
|-|[21](20191021_jeffrey)|[22](20191022_jeffrey)|[23](20191023_jeffrey)|[24](20191024_jeffrey)|[25](20191025_jeffrey)|-|
|-|[28](20191028_jeffrey)|[29](20191029_jeffrey)|[30](20191030_jeffrey)|[31](20191031_jeffrey)| | |



---



- 01
  - M300 - issue - 0000722: uboot can not turn on the IO control power at 2 port model but can turn on at 4 port lan model
- 02
  - M330[develop] - now our gre support 2 tunnels
  - M330[release/v0.07] - add the warning message to remind user that "all existing connections will be dropped after 
  - M300[release/v2.02] - warning user that "all existing connections will be dropped after apply"apply"
- 03
  - M330[develop] - 'WiFi STA' function is not available when 'WAN Priority' is 'LTE Only' or 'ETH Only'
  - M330[develop] - add 'WiFi Only' option for 'WAN > Priority'
  - M330[develop] - display 'LTE Net Mode' when 'WAN Priority' is 'WiFi Only'
  - M330[develop] - The Step 2. WAN Setting of 'Setting Wizard' now support 'WiFi Only' WAN Priority option
- 04
- 07
  - M330[release/v0.07] - at 'LTE > GPS Track'
    - fix the problem about Latitude and Longitude are empty
    - thinner the track path
  - M330[release/v0.07] - let 'LTE > GPS Track' open in new tab
  - M330[release/v0.07] - bigger the size of 'LTE > GPS Track'
- 08
  - M330[release/v0.07] to yuncore - 014B00000072EA20_manufacture
- 09
  - M330[develop] - add 'IP Routing > Policy Route' web page
  - M330[develop] - add 'Service > ECMP' web page
  - M330[release/v0.07] - add the online manual for 'LTE > GPS Track'
  - M330[release/v0.07] - higher the map at 'LTE > GPS Track'
- 14
  - M330[release/v0.08] - correct the ambiguity after merge branch 'release/v0.07' to 'develop'
  - M330[release/v0.08] - correct the apply logic of gre module
  - M330[release/v0.08] - use 'Health Check Internal Service' to indicate the status to MODULE_ECMP
- 15
  - M330[release/v0.08] - correct the problem about the version number constant - bigger than 7
  - M330[release/v0.08] - use ICOS_msg_sendto() after ICOS_BOOTINIT_DONE
- 16
  - M330[release/v0.08] - at 'IP Routing > Policy Route', use 2 nav: 'Setting' and 'Status'
  - M330[release/v0.08] - hide the 'Type' field from 'Config' nav of 'LTE > GPS'
- 17
  - M330[release/v0.08] - use 'signal_icon' instead of 'signal_level' at 'WAN > WiFi STA' page to indicate the signal
  - M330[release/v0.08] - display the error message when apply fail at 'Service > ECMP'
  - M330[release/v0.08] - add 2 panels at 'Status' page: 'WAN WiFi' and 'WiFi AP'
  - M330[release/v0.08] - wrap panels by related flag at 'Status' page
  - M330[release/v0.08] - display information base on current default gateway interface
- 18
  - M330[release/v0.08] - change the range of 'Interval' to (10 ~ 3600 Seconds) at 'LTE > GPS' page
  - M330[release/v0.08] - use small picture(png) to indicate the wifi signal at 'WAN > WiFi STA'
  - M330[release/v0.08] - use small picture(png) to indicate the wifi signal at top babber
- 21
  - M330[release/v0.08] - append a random value to the request to prevent the cache problem at IE browser
  - M330[release/v0.08] - force the mtu of gre tunnel interface to 1400 (default is 1500 - 24 = 1476)
  - M330[release/v0.08] - use SHM_ID - SHM_FIRMWARE_UPGRADING to indicate the status of the firmware upgrade
  - M330[release/v0.08] - at schedule-reboot module, each type:
    - interval
      - use ICOS_shm_status_getInt(SHM_FIRMWARE_UPGRADING) to decide whether reboot or not
    - 'Per Day', 'Per Week' and 'Per Month'
      - modify 'schedule_reboot.sh'
        - refer to existence of '/tmp/fwupgrading'to decide whether reboot or not
  - M330[release/v0.08] - at FirmwareUpgrade.sh
    - use a file to indicate that firmware is upgrading currently
- 22
  - M330[release/v0.08] - while applying GRE, take a rest before send messages
  - M330[release/v0.08] - update the number of GRE connection after event ICOS_WAN_GATEWAY_UPDATE
- 23
  - GPS Track Server
- 24
  - GPS Track Server
- 25
  - GPS Track Server
- 28
  - M330[release/v0.08] - add 'DO' panel at 'Status' page
  - GPS Track Server
- 29
  - M360P - Avoid partition is empty from production line
- 30
  - uboot-m360[master] - Before uboot bring up the system via Flash, uboot should verify each image at each slot first
  - M360P[release/v1.05] - correct the problem about the bootloader version at 'Identification' page
  - M360P[release/v1.05] - update the release note about the modification of bootloader
- 31
  - M360P[release/v1.05] - offer a 2 generation gre module which support up to 12 tunnels
  - M360P[release/v1.05] - shorten the rest time between apply each 'active' gre tunnel





