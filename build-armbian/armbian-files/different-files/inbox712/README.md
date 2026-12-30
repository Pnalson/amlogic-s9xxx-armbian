# inBox712 support status

The board-specific Broadcom Wi-Fi calibration/NVRAM file is not available yet:

`/lib/firmware/brcm/brcmfmac4356-sdio.inhand,inbox712.txt`

Do not substitute another board's calibration data. The generic BCM4356
firmware and Bluetooth patch are available, but this board-specific file still
needs to be recovered from the original system.

The bootloader layout has not been confirmed. This board is therefore listed
as experimental and is not included in default image builds.
