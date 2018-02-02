


2018-02
---

|日|一|二|三|四|五|六|
|---|---|---|---|---|---|---|
| | | | |[01](20180201_jeffrey)|[02](20180202_jeffrey)|-|
|-|[05](20180205_jeffrey)|[06](20180206_jeffrey)|[07](20180207_jeffrey)|[08](20180208_jeffrey)|[09](20180209_jeffrey)|-|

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






