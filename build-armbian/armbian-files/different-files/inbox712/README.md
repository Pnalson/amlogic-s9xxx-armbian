# inBox712 support status

The supplied boot partition also contains the stock NanoPi M4 v2 DTB. The
uploaded inBox712 DTB is not a simple rename of it: it has its own model and
compatible strings and board-specific GPIO, LED, fan, PCIe, and ES8316 nodes.
The matching wireless NVRAM suggests the software may have started from a
NanoPi M4 v2 configuration, but keep using the inBox712 DTB.

The supplied firmware archive contains the generic BCM4356 NVRAM file used by
the inBox712 system. Its contents exactly match
`brcmfmac4356-sdio-nanopi-m4v2.txt` in that archive. The inBox712 boot log shows
the driver falling back from the missing compatible-specific filename and then
successfully initializing the BCM4356 firmware. The board-specific file in
this profile is that same known-working fallback, so the driver no longer
needs to log a missing-file warning. Wi-Fi association and RF performance
still need testing.

The separate `rkwifi/nvram_ap6356s.txt` file is not used by the `brcmfmac`
driver and is intentionally not substituted.

The bootloader layout has not been confirmed. This board is therefore listed
as experimental and is not included in default image builds.
