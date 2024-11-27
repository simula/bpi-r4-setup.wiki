# Ubus Notes

Scratchpad with various notes regarding ubus data collection.

## Links / Resources

- https://hackmd.io/@rYMqzC-9Rxy0Isn3zClURg/H1BY98bRw#UBUS-tools
- https://openwrt.org/docs/techref/ubus

## Misc notes

Library for ubus in Python allows to subscribe to events in ubus structures, when they change: https://github.com/rytilahti/python-ubus
The workflow can be implemented as follows:

1. Retrieve first sample of metadata via PULL request from UBUS
2. Subscribe for changes from UBUS interface
3. Reuse observer from metadata.py in nne-nodetools for parameter that are interesting for us

There will be a bit of integration necessary, because each hardware modem gives different info via UBUS, but on positive side it is json and documented
There is even openwrt package for that python library