


2018-01
---

|日|一|二|三|四|五|六|
|---|---|---|---|---|---|---|
| | |[02](20180102_jeffrey)|[03](20180103_jeffrey)|[04](20180104_jeffrey)|[05](20180105_jeffrey)|-|
|-|[08](20180108_jeffrey)|[09](20180109_jeffrey)|[10](20180110_jeffrey)|[11](20180111_jeffrey)|[12](20180112_jeffrey)|-|
|-|[15](20180115_jeffrey)|[16](20180116_jeffrey)|[17](20180117_jeffrey)|[18](20180118_jeffrey)|[19](20180119_jeffrey)|-|

---

- 20180102
  - git flow feature start pptpd
  - add compile flag 'PROSRC_PPTPD'
  - copy the opensrc 'pptpd-1.4.0' from project '579X'
  - git flow feature finish pptpd
  - modify the opensrc 'pptpd-1.4.0' for passing compile
  - add 'pptpd' icos module
  - add 'pptpd' CGI
- 20180103
  - correct _json_2_setting_handle() part
  - add 'pptpd' web page
  - move some functions from menu group 'service' to the other group:
  - modify the 'pptpd' configurations
  - fix typo
  - implement the apply() fot 'pptpd'
  - add a 'ACCEPT' rule for PPTP protocol in chain 'APP_IN'
  - add rule to nat-postrouting 'PptpPostRouting' according setting while apply()
- 20180104
  - 寫 PPTP Server 的 proposal
  - fix typo
  - 重新申請了 linode 帳號
  - 整理了一個 project - https://github.com/silenceuncrio/laravel_1
    - 利用 laradock 可以很快的建立出 laravel 的工作環境
- 20180105
  - reserve the ppp unit number for pptpd
  - correct the ppp unit number order for pptpd
  - turn on the compile flag 'PROSRC_PPTPD' for all customer profiles

---

- 20180108
fix pptpd compile error
modify the web ui for 'Dual APN'
modify the 'Dual APN' web page according to original designer
- 20180108
review
- 20180110
remove the whole menu group 'WAN' when 'PROSRC_2APN' defined
add web ui for 'L2TP'
- 20180111
change a way of c preprocessor to wrap wan menu group
- 20180112

---





