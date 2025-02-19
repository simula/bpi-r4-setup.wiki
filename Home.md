
## Motivation

Why using the BPI-R4 in CRNA / SimulaMet?

- Banana Pi is an OpenSource hardware project. Schematics, layouts, specifications, etc. are openly available. Research results do not depend on proprietary setups or platforms with restricted availability. 
- Modular design: 2x Mini-PCI Express (mPCIe), 2x M2, 2x GBIC for different configurations (optical fiber, 5G/cellular, WLAN, NVM SSD), Raspberry-PI inspired I/O connectivity.
- Sufficient CPU and RAM. Suitable for deploying experiments in the field.

## Various Resources

- OpenWRT documentation: https://openwrt.org/inbox/toh/sinovoip/bananapi_bpi-r4?s[]=bpi&s[]=r4
- Community Documentation (Wiki): https://wiki.banana-pi.org/Banana_Pi_BPI-R4
- Vendor documentation: https://docs.banana-pi.org/en/BPI-R4/BananaPi_BPI-R4
- Hardware watchdog discussion (regarding BPI-R3 - sic): https://forum.banana-pi.org/t/bpi-r3-hardware-watchdog/15982
- Personal homepage, nice articles on BananaPi (different articles in English and German. Change language if needed.)  https://www.fw-web.de/dokuwiki/doku.php?id=start
- Daniel on SIM-card detection problem: https://forum.banana-pi.org/t/banana-pi-bpi-r4-4g-5g-module-sim-card-missing-in-modem-manager/17944
- Daniel is doing awesome stuff fixing PCIe on R4 for modems. Must read: https://forum.banana-pi.org/t/bpi-r4-how-to-activate-key-b-pcie2-11280000-solved/17295
- Quectel Support documents
  - https://files.waveshare.com/upload/7/78/Quectel_RG50xQ_RM5xxQ_Series_AT_Commands_Manual_V1.2.pdf - ([Archive](https://web.archive.org/web/20250129142738/https://download.kamami.pl/p1181861-Quectel_RG50xQ_RM5xxQ_Series_AT_Commands_Manual_V1.2.pdf))
  - Multi GNSS: https://files.waveshare.com/upload/8/87/Quectel_RG50xQ_RM5xxQ_Series_GNSS_Application_Note_V1.1.pdf
 
## Table of Contents
- [Prototype Betterway 01](Prototype‐betterway‐01) - first PoC-prototype
- [UBUS notes](ubus-notes) - notes in UBUS data retrieval

