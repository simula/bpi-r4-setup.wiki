
First prototype / first BPI-R4 at CRNA. Hostname: `betterway-01`

[[/images/betterway-01-01.jpeg]]
[[/images/betterway-01-03.jpeg]]

[[/images/betterway-01-02.jpeg]]


## Purpose:

Proof-of-Concept prototyping of the BPI-R4 platform. Prototyping:
  - Multiple cellular modems 5G: Performance of 5G cards in miniPCIe slots. Notably: Is USB 2.0 a bottleneck? Are there 5G modems utilizing the PCIe-lane?
  - Meta-data collection / ubus data retrieval
  - Execution of docker-base experiments
  - Overall device stability, suitability and usability in the context of CRNA.

## Current status

The device is:
- Partially assembled (no SIM cards, no SSD)
- Running OpenWRT 24.10 RC2 (ask Jan for password)
- Operating in the CRNA-lab

Open ToDos:
- Attach and configure SIM-cards. Note: https://openwrt.org/docs/guide-user/network/wan/wwan/ltedongle
- Configure 5G modems to run in PCIE mode - note possible problems with the PCI bus: https://github.com/openwrt/openwrt/issues/14767. Note that this is a longer task that could include to research different drivers (especially alternatives to mbim) in OpenWRT, BananaPI or Quectel-Forums
- Swap Remaining 4G modem with 5G one (one is swapped with a Minipcie -> 5G Adapter)
- Provide remote access for software development.
- Attach SSD
- Check for build-in GPS receiver
- Play with watchdog / Uboot rescue (if time permits)


## Bill of Materials
Installed:
- BPI-R4 "package", i.e. PCB, case (vendor, metal), heat sink (active fan), Power-Supply
- 1x Sierra Wireless MC7455 Qualcomm® Snapdragon™ X7 LTE-A (USB-ID: ID 1199:9071), mPCIe (to be replaced by 5G card), 2x u.fl pigtails with antennas.
- 2x Quectel RM500Q-GL, M2, 4x ipex-pigtail with antenna (each)
- 1x microSD, 32 GB

Not installed / missing / needed:
- SSD: M.2 KeyM - _Size: 2280_, 1x PCIE lane
- (one remaining) M.2 5G modem in mPCIe-slot using a mPCIe -> M.2 Key B adapter that wires the USB-lanes. (Note: Key B connector)
- Glue for the ipex-pigtails (Actually needed? Possibly not - e.g. https://www.flyingtech.co.uk/product/receiver-antenna-fixing-glue-for-u-f-l-ipex-connectors/)
- SIM cards

## Miscellaneous Testing

### 2024-12-16 - M.2

Configuration:

* QIM driver
* USB-mode (i.e. USB 3)
* Telenor SIM



```
# uqmi -d /dev/cdc-wdm0 --get-data-status --get-signal-info
"connected"
[
	{
		"type": "lte",
		"rssi": -52,
		"rsrq": -10,
		"rsrp": -82,
		"snr": 10.400000
	},
	{
		"type": "5gnr",
		"rsrp": -95,
		"snr": 9.000000,
		"rsrq": -12
	}
]
root@betterway-01:~# uqmi -d /dev/cdc-wdm0 --get-data-status --get-current-settings
"connected"
{
	"pdp-type": "ipv4",
	"ip-family": "ipv4",
	"mtu": 1500,
	"ipv4": {
		"ip": "2.151.139.101",
		"dns1": "193.213.112.4",
		"dns2": "130.67.15.198",
		"gateway": "2.151.139.102",
		"subnet": "255.255.255.252"
	},
	"ipv6": {
		
	},
	"domain-names": {
		
	}
}
```
[[/images/misc-testing-betterway-01/2024-12-16-telenor-sim-m2-qmi-usb.3.png]]

### 2024-12-16 - MiniPCI Express

Configuration:

* QIM driver
* USB-mode (i.e. USB 2.0)
* Telenor SIM

```
uqmi -d /dev/cdc-wdm3 --get-data-status --get-signal-info
"connected"
[
	{
		"type": "lte",
		"rssi": -54,
		"rsrq": -11,
		"rsrp": -85,
		"snr": 6.800000
	},
	{
		"type": "5gnr",
		"rsrp": -97,
		"snr": 11.000000,
		"rsrq": -14
	}
]
```

[[images/misc-testing-betterway-01/2024-12-16-telenor-sim-minipcie-qmi-usb.2.png]]