


2020-02
---

|日|一|二|三|四|五|六|
|---|---|---|---|---|---|---|
| | | | | | |-|
|-|[03](20200203_jeffrey)|[04](20200204_jeffrey)|[05](20200205_jeffrey)|[06](20200206_jeffrey)|[07](20200207_jeffrey)|-|
|-|[10](20200210_jeffrey)|[11](20200211_jeffrey)|[12](20200212_jeffrey)|[13](20200213_jeffrey)|[14](20200214_jeffrey)|-|

---

- 03
  - porting gre from m330 to m300
    - Makefile of grek need **CFLAGS += -D_DEFAULT_SOURCE**
  - in customer profile, no more PROSRC_GRE_2G or PROSRC_GRE_3G, only PROSRC_GRE
  - M300[develop] - porting new gre module from m330
- 04
  - M300: set /proc/sys/net/ipv4/conf/gre1/accept_local to 1; unable response to gre keepalive request
  - M300[release/v2.03] - remove keepalive function from gre
- 05
  - M300[release/v2.03] - no more greK needed
    - grek is the service offer the gre tunnel keepalive
  - M300[release/v2.03] - no more iweb needed
    - web server: iweb is already replaced by lighttpd
  - M300[release/v2.03] - correct the path of 'ip'
  - application note: BGP over GRE for customer ADVICE
  - m330[release/v0.09] - more user friendly the 'WAN > Priority' page
    - while applying, disabled all configurable fields
    - even user press 'Esc' to escape the 'Reboot' after apply, keep the last apply values
      - then the 'Reboot' verification logic works fine
- 06
  - testing m350 response to gre keepalive with accept_local=1
    - yes
  - m330[release/v0.09] - add 'Diagnosis > TTY2TCP' for all profile
  - m350[develop] - porting gre from m330
    - in grek, also concern with htons and ntohs
    - these concern should apply to m330
  - m330[release/v0.09] - use ntohs and htons correctly to ignore the Big/Little-Endian effect
  - let the web getting better in new project
  - m350[develop] - update Font Awesome from version 4.6.3 to 5.12.1
    - then we have more icon to use; like icon for see/un-see the password
  - m350[develop] - give all types of webfonts for fontawsome
    - ie browser is not like chrome; we should use different browser when implementing web related jobs
  - m350[develop] - at online manual, use the same source of font awesome as main application
    - save some image size
- 07




