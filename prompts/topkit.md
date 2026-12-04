my feedback for penyesuaian:
- ubah `./bin/` jadi `./bins/`
- ubah `./lib/` jadi `./libs/`
- untuk `./scripts/dev/` yang berhubungan dengan git/editor, langsung taruh di `./works/` saja (i work as programmer)
- untuk `./linux/devices/` langsung `./devices/`
- untuk `./docs/` ubah jadi `./panduan/`
- kasih folder baru `./utils/` dan `./tools/`, aku juga gak tau bedanya apa, help me.

apa bedanya utils,tools,scripts?

perbarui `001.md`.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

kalo begitu `./works/` gak jadi aja.

untuk kedalaman folder, 1 atau 2 aja.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

untuk `CHANGE.txt` tetap di root sebagai versioning/changelog, i renamed it to `CHANGE.md`.

untuk `apps/gallery/` bebas, aku percayakan padamu.

untuk `git/editor/server` mending di root `./dev/`.

kalo begitu, scripts untuk pekerjaan sehari2 taruh di `./dev/` aja.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

untuk `./utils/` dan `./tools/` gabung jadi `./kits/`.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

untuk `./bins/` no need,
pakai `./tux/` untuk scripts khusus linux,
pakai `./win/` untuk scripts khusus windows.

untuk `./panduan/` for now no need.

untuk scripts yatim, bisa taruh di:
- `./kits/`
- `./tux/` kalo itu khusus linux, seperti wine dan xvfb.
- `./win/`

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

untuk `./utils/` dan `./tools/` ganti jadi `./kits/` aja.

perbarui `001.md`.

untuk sisanya LGTM, bisa eksekusi.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
give me your thought.
for this solution `/home/anoop/topkit/devices/ath11k-kernel-reset.sh`
for this problem `/home/anoop/topkit/docs/001.md`.
━━━━━━━━━━

no need for `Adding safety checks`, keep it bare minimum.

result for `sudo dmesg | grep ath11k`
```txt
anoop@elitebook:~/topkit$ 
[    8.867988] ath11k_pci 0000:01:00.0: BAR 0 [mem 0xfb000000-0xfb1fffff 64bit]: assigned
[    8.868004] ath11k_pci 0000:01:00.0: enabling device (0000 -> 0002)
[    8.868506] ath11k_pci 0000:01:00.0: MSI vectors: 32
[    8.868512] ath11k_pci 0000:01:00.0: wcn6855 hw2.0
[    8.868859] ath11k_pci 0000:01:00.0: firmware: failed to load ath11k/WCN6855/hw2.0/firmware-2.bin (-2)
[    8.868871] ath11k_pci 0000:01:00.0: firmware: failed to load ath11k/WCN6855/hw2.0/firmware-2.bin (-2)
[    8.868882] ath11k_pci 0000:01:00.0: firmware: failed to load ath11k/WCN6855/hw2.0/firmware-2.bin (-2)
[    9.759152] ath11k_pci 0000:01:00.0: chip_id 0x2 chip_family 0xb board_id 0xff soc_id 0x400c0200
[    9.759161] ath11k_pci 0000:01:00.0: fw_version 0x11088c35 fw_build_timestamp 2024-04-17 08:34 fw_build_id WLAN.HSP.1.1-03125-QCAHSPSWPL_V1_V2_SILICONZ_LITE-3.6510.41
[   10.119840] ath11k_pci 0000:01:00.0 wlp1s0: renamed from wlan0
[   10.132295] ath11k_pci 0000:01:00.0: Failed to set the requested Country regulatory setting
[   10.132305] ath11k_pci 0000:01:00.0: failed to process regulatory info -22
[   10.132597] ath11k_pci 0000:01:00.0: Failed to set the requested Country regulatory setting
[   10.132601] ath11k_pci 0000:01:00.0: failed to process regulatory info -22
[  163.705845] ath11k_pci 0000:01:00.0: failed to enqueue rx buf: -28
[  168.035691] ath11k_pci 0000:01:00.0: failed to enqueue rx buf: -28
```
━━━━━━━━━━
this not even existed `apt search ath11k-firmware`, what are you talking about.

for `Install appropriate firmware` everything is already installed as part of debian desktop.

try search it on the internet.
━━━━━━━━━━
btw for `ls -1a /lib/firmware/ath11k/WCN6855/*/` result

```
/lib/firmware/ath11k/WCN6855/hw2.0/:
.
..
amss.bin
board-2.bin
m3.bin
regdb.bin

/lib/firmware/ath11k/WCN6855/hw2.1/:
.
..
amss.bin
board-2.bin
m3.bin
regdb.bin
```
btw what you mean by this `Using journal logging instead of echo for better debuggability`
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
