This page lists all known Wacom devices. The "Linux" column indicates that minimum kernel version that natively supports the tablet. The "input-wacom" column indicates the minimum kernel version that the tablet can be made to work with if you [install the input-wacom driver](https://github.com/linuxwacom/input-wacom/wiki/Installing-input-wacom-from-source). The "libwacom" column indicates the minimum version of the [libwacom library](https://github.com/linuxwacom/libwacom/wiki) that must be installed to configure the tablet through the GNOME Control Center.

You can check your kernel version by running `uname -r`, and check your libwacom version with the help of your distribution's package management tools.

Basic information on the format of model numbers can be found in the [[model number cheatsheet]].

## USB Peripherals

| Device ID| Model Number| Model Name| Notes| Linux| input-wacom| libwacom|
|-|-|-|-|-|-|-|
| 0531:0100| CTC4110WL| Wacom One Pen tablet small| PC Mode | | |
| 0531:0102| CTC6110WL| Wacom One Pen tablet medium| PC Mode | | |
| 0531:0104| CTC4110WL| Wacom One Pen tablet small| Android Mode | | |
| 0531:0105| CTC6110WL| Wacom One Pen tablet medium| Android Mode | | |
| 056a:0003| PTU-600| Cintiq Partner| | 2.6.22| 2.6.30|
| 056a:0010| ET-0405| Graphire| | 2.6.22| 2.6.30| 0.25 |
| 056a:0011| ET-0405A| Graphire2 (4x5)| | 2.6.22| 2.6.30| 0.28 |
| 056a:0012| ET-0507A| Graphire2 (5x7)| | 2.6.22| 2.6.30| 0.28 |
| 056a:0013| CTE-430| Graphire3 (4x5)| | 2.6.22| 2.6.30| 0.3 |
| 056a:0014| CTE-630| Graphire3 (6x8)| | 2.6.22| 2.6.30| 0.3 |
| 056a:0015| CTE-440| Graphire4 (4x5)| | 2.6.22| 2.6.30| 0.3 |
| 056a:0016| CTE-640| Graphire4 (6x8)| | 2.6.22| 2.6.30| 0.31 |
| 056a:0017| CTE-450| Bamboo Fun (4x5)| | 2.6.25| 2.6.30|
| 056a:0018| CTE-650| Bamboo Fun (6x8)| | 2.6.25| 2.6.30|
| 056a:0019| CTE-631| Bamboo One| | 2.6.28| 2.6.30|
| 056a:0020| GD-0405| Intuos (4x5)| | 2.6.22| 2.6.30| 0.3 |
| 056a:0021| GD-0608| Intuos (6x8)| | 2.6.22| 2.6.30| 0.3 |
| 056a:0022| GD-0912| Intuos (9x12)| | 2.6.22| 2.6.30| 0.3 |
| 056a:0023| GD-1212| Intuos (12x12)| | 2.6.22| 2.6.30| 0.3 |
| 056a:0024| GD-1218| Intuos (12x18)| | 2.6.22| 2.6.30| 0.3 |
| 056a:0026| PTH-450| Intuos5 touch (S)| | 3.5| 2.6.30†| 0.4 |
| 056a:0027| PTH-650| Intuos5 touch (M)| | 3.5| 2.6.30†| 0.4 |
| 056a:0028| PTH-850| Intuos5 touch (L)| | 3.5| 2.6.30†| 0.4 |
| 056a:0029| PTK-450| Intuos5 (S)| | 3.5| 2.6.30| 0.4 |
| 056a:002a| PTK-650| Intuos5 (M)| | 3.5| 2.6.30| 0.4 |
| 056a:0030| PL400| | | 2.6.22| 2.6.30|
| 056a:0031| PL500| | | 2.6.22| 2.6.30|
| 056a:0032| PL600| | | 2.6.22| 2.6.30|
| 056a:0033| PL600SX| | | 2.6.22| 2.6.30|
| 056a:0034| PL550| | | 2.6.22| 2.6.30|
| 056a:0035| PL800| | | 2.6.22| 2.6.30|
| 056a:0037| PL700| | | 2.6.22| 2.6.30|
| 056a:0038| PL510| | | 2.6.22| 2.6.30|
| 056a:0039| DTU-710| | | 2.6.22| 2.6.30|
| 056a:003a| DTI-520| | Stylus?| | | 0.5 |
| 056a:003b| DTI-520| | Eraser?| | |
| 056a:003f| DTZ-2100| Cintiq 21UX| | 2.6.22| 2.6.30| 0.3 |
| 056a:0041| XD-0405-U| Intuos2 (4x5)| | 2.6.22| 2.6.30| 0.3 |
| 056a:0042| XD-0608-U| Intuos2 (6x8)| | 2.6.22| 2.6.30| 0.3 |
| 056a:0043| XD-0912-U| Intuos2 (9x12)| | 2.6.22| 2.6.30| 0.3 |
| 056a:0044| XD-1212-U| Intuos2 (12x12)| | 2.6.22| 2.6.30| 0.3 |
| 056a:0045| XD-1218-U| Intuos2 (12x18)| | 2.6.22| 2.6.30| 0.3 |
| 056a:0057| DTK-2241| | | 3.10| 2.6.30| 0.8 |
| 056a:0059| DTH-2242| | pen/pad sensor| 3.9| 2.6.30| 0.8 |
| 056a:005b| DTH-2200| Cintiq 22HD Touch| pen/pad sensor| 3.10| 2.6.30| 0.8 |
| 056a:005d| DTH-2242| | touch sensor| 3.9| 2.6.38| 0.22 |
| 056a:005e| DTH-2200| Cintiq 22HD Touch| touch sensor| 3.10| 2.6.38| 0.22 |
| 056a:0060| FT-0405| Volito, PenPartner, PenStation (4x5)| | 2.6.22| 2.6.30|
| 056a:0061| FT-0203| Volito, PenPartner, PenStation (2x3)| | 2.6.22| 2.6.30|
| 056a:0062| CTF-420| Volito2| | 2.6.22| 2.6.30|
| 056a:0063| CTF-220| BizTablet| | 2.6.22| 2.6.30|
| 056a:0064| CTF-221| PenPartner2| | 2.6.22| 2.6.30|
| 056a:0065| MTE-450| Bamboo| | 2.6.23| 2.6.30| 0.21 | 0.21 |
| 056a:0069| CTF-430| Bamboo One| | 2.6.25| 2.6.30| 0.4 |
| 056a:006a| CTE-460| Bamboo One Pen (S)| | 3.1| 2.6.30|
| 056a:006b| CTE-660| Bamboo One Pen (M)| | 3.1| 2.6.30|
| 056a:0084| ACK-40401| Wireless Accessory Kit| | 3.4| 2.6.38|
| 056a:00b0| PTZ-430| Intuos3 (4x5)| | 2.6.22| 2.6.30| 0.3 |
| 056a:00b1| PTZ-630| Intuos3 (6x8)| | 2.6.22| 2.6.30| 0.3 |
| 056a:00b2| PTZ-930| Intuos3 (9x12)| | 2.6.22| 2.6.30| 0.3 |
| 056a:00b3| PTZ-1230| Intuos3 (12x12)| | 2.6.22| 2.6.30| 0.3 |
| 056a:00b4| PTZ-1231W| Intuos3 (12x19)| | 2.6.22| 2.6.30| 0.3 |
| 056a:00b5| PTZ-631W| Intuos3 (6x11)| | 2.6.22| 2.6.30| 0.3 |
| 056a:00b7| PTZ-431W| Intuos3 (4x6)| | 2.6.22| 2.6.30| 0.3 |
| 056a:00b8| PTK-440| Intuos4 (4x6)| | 2.6.31| 2.6.30| 0.3 |
| 056a:00b9| PTK-640| Intuos4 (6x9)| | 2.6.31| 2.6.30| 0.1 |
| 056a:00ba| PTK-840| Intuos4 (8x13)| | 2.6.31| 2.6.30| 0.3 |
| 056a:00bb| PTK-1240| Intuos4 (12x19)| | 2.6.31| 2.6.30| 0.3 |
| 056a:00bc| PTK-540WL| Intuos4 Wireless| | 2.6.35| 2.6.30| 0.1 |
| 056a:00c0| DTF-720| | | 2.6.22| 2.6.30| 0.5 |
| 056a:00c2| | | DTF-720a?| 2.6.31| 2.6.30|
| 056a:00c4| DTF-521| | | 2.6.22| 2.6.30|
| 056a:00c5| DTZ-2000W| Cintiq 20WSX| | 2.6.26| 2.6.30| 0.3 |
| 056a:00c6| DTZ-1200W| Cintiq 12WX| | 2.6.25| 2.6.30| 0.3 |
| 056a:00c7| DTU-1931| | | 2.6.28| 2.6.30| 0.8 |
| 056a:00cc| DTK-2100| Cintiq 21UX| | 2.6.35| 2.6.30| 0.2 |
| 056a:00ce| DTU-2231| | | 2.6.36| 2.6.30| 0.5 |
| 056a:00d0| CTT-460| Bamboo Touch| | 2.6.37| 2.6.30‡| 0.18 |
| 056a:00d1| CTH-460| Bamboo Pen & Touch| | 2.6.37| 2.6.30‡| 0.18 |
| 056a:00d2| CTH-461| Bamboo Fun/Craft/Comic Pen & Touch (S)| | 2.6.37| 2.6.30‡| 0.18 |
| 056a:00d3| CTH-661| Bamboo Fun/Comic Pen & Touch (M)| | 2.6.37| 2.6.30‡| 0.18 |
| 056a:00d4| CTL-460| Bamboo Pen (S)| | 2.6.37| 2.6.30| 0.18 |
| 056a:00d5| CTL-660| Bamboo Pen (M)| | 3.1| 2.6.30| 0.18 |
| 056a:00d6| CTH-460(A)| Bamboo Pen & Touch| | 2.6.38| 2.6.30‡| 0.18 |
| 056a:00d7| CTH-461(A)| Bamboo Fun/Craft/Comic Pen & Touch (S)| | 2.6.38| 2.6.30‡| 0.18 |
| 056a:00d8| CTH-661(A)| Bamboo Fun/Comic Pen & Touch (M)| | 2.6.37| 2.6.30‡| 0.18 |
| 056a:00d9| CTT-460(A)| Bamboo Touch| | NO| NO| 0.18 |
| 056a:00da| CTH-461SE| Bamboo Pen & Touch Special Edition (S)| | 2.6.37| 2.6.30‡| 0.18 |
| 056a:00db| CTH-661SE| Bamboo Pen & Touch Special Edition (M)| | 2.6.37| 2.6.30‡| 0.18 |
| 056a:00dc| CTT-470| Bamboo Touch| | NO| NO| 0.18 |
| 056a:00dd| CTL-470| Bamboo Connect| | 3.3| 2.6.30*†| 0.18 |
| 056a:00de| CTH-470| Bamboo Capture/Manga| | 3.3| 2.6.30*†| 0.18 |
| 056a:00df| CTH-670| Bamboo Create/Fun| | 3.3| 2.6.30*†| 0.18 |
| 056a:00f0| DTU-1631||| 2.6.36| 2.6.30| 0.5 |
| 056a:00f4| DTK-2400| Cintiq 24HD| pen/pad sensor| 3.3| 2.6.30| 0.3 |
| 056a:00f6| DTH-2400| Cintiq 24HD touch| touch sensor| 3.7| 2.6.38| 0.22 |
| 056a:00f8| DTH-2400| Cintiq 24HD touch| pen/pad sensor| 3.6| 2.6.30| 0.7 |
| 056a:00fa| DTK-2200| Cintiq 22HD| pen/pad sensor| 3.6| 2.6.30| 0.7 |
| 056a:00fb| DTU-1031| | | 3.14| 2.6.30| 0.9 |
| 056a:0221| MDP-123| Wacom Inkling| | | |
| 056a:0300| CTL-471| Bamboo Splash, One by Wacom (S)| | 3.11| 2.6.30*| 0.20 |
| 056a:0301| CTL-671| One by Wacom (M)| | 3.11| 2.6.30*| 0.20 |
| 056a:0302| CTH-480| Intuos Pen & Touch (S)| | 3.14| 2.6.30*†| 0.9 |
| 056a:0303| CTH-680| Intuos Pen & Touch (M)| | 3.14| 2.6.30*†| 0.9 |
| 056a:0304| DTK-1300| Cintiq 13HD| | 3.1| 2.6.30| 0.8 |
| 056a:0304| DTK-1301| Cintiq 13HD| | 3.1| 2.6.30| 0.8 |
| 056a:030e| CTL-480| Intuos Pen (S)| | 3.14| 2.6.30*| 0.9 |
| 056a:0314| PTH-451| Intuos pro (S)| | 3.13| 2.6.30†| 0.8 |
| 056a:0315| PTH-651| Intuos pro (M)| | 3.13| 2.6.30†| 0.8 |
| 056a:0317| PTH-851| Intuos pro (L)| | 3.13| 2.6.30†| 0.8 |
| 056a:0318| CTH-301| Bamboo Pad| | 4.1| 3.17| 0.28 |
| 056a:0319| CTH-300| Bamboo Pad wireless| | 4.1| 3.17| 0.28 |
| 056a:0323| CTL-680| Intuos Pen (M)| | 3.19| 2.6.30*| 0.12 |
| 056a:032a| DTK-2700| Cintiq 27QHD| | 4.0| 2.6.30*| 0.12 |
| 056a:032b| DTH-2700| Cintiq 27QHD touch| pen/pad sensor| 4.0| 2.6.30*| 0.12 |
| 056a:032c| DTH-2700| Cintiq 27QHD touch| touch sensor| 4.0| 2.6.38| 0.22 |
| 056a:032f| DTU-1031X| | | 3.19| 2.6.30| 0.12 |
| 056a:0331| ACK-411050| ExpressKey Remote| | 4.3| 2.6.38| 0.17 |
| 056a:0333| DTH-1300| Cintiq 13HD Touch| pen/pad sensor| 4.1| 2.6.30| 0.14 |
| 056a:0335| DTH-1300| Cintiq 13HD Touch| touch sensor| 4.1| 2.6.38| 0.22 |
| 056a:0336| DTU-1141| | | 4.2| 2.6.30| 0.13 |
| 056a:033b| CTL-490| Intuos Draw small| | 4.4| 2.6.30*†| 0.16 |
| 056a:033c| CTH-490| Intuos Art/Photo/Comic small| | 4.4| 2.6.30*†| 0.16 |
| 056a:033d| CTL-690| Intuos Draw medium| | 4.4| 2.6.30*†| 0.16 |
| 056a:033e| CTH-690| Intuos Art medium| | 4.4| 2.6.30*†| 0.16 |
| 056a:0343| DTK-1651| | | 4.4| 2.6.30| 0.19 |
| 056a:034f| DTH-1320| Cintiq Pro 13| pen/pad sensor| 4.12| 2.6.30| 0.25 |
| 056a:0350| DTH-1620| Cintiq Pro 16| pen/pad sensor| 4.12| 2.6.30| 0.25 |
| 056a:0351| DTH-2420/DTH-2421| Cintiq Pro 24| pen/pad sensor| 4.12 | 2.6.30 | 0.28 |
| 056a:0352| DTH-3220/DTH-3221| Cintiq Pro 32| pen/pad sensor| 4.12 | 2.6.30 | 0.28 |
| 056a:0353| DTH-1320| Cintiq Pro 13| touch sensor| 4.12| 2.6.30| 0.25 |
| 056a:0354| DTH-1620| Cintiq Pro 16| touch sensor| 4.12| 2.6.30| 0.25 |
| 056a:0355| DTH-2420/DTH-2421| Cintiq Pro 24| touch sensor| 4.12 | 2.6.30 | 0.28 |
| 056a:0356| DTH-3220/DTH-3221| Cintiq Pro 32| touch sensor| 4.12 | 2.6.30 | 0.28 |
| 056a:0357| PTH-660| Intuos Pro medium| 2nd-generation (USB interface)| 4.11| 2.6.30| 0.24 |
| 056a:0358| PTH-860| Intuos Pro large| 2nd-generation (USB interface)| 4.11| 2.6.30| 0.24 |
| 056a:0359| DTU-1141B|| pen sensor| 4.10| 2.6.32| 0.42 |
| 056a:035A| DTH-1152|| pen sensor| 4.10| 2.6.30| 0.26 |
| 056a:0368| DTH-1152|| touch sensor| 4.10| 2.6.30| 0.26 |
| 056a:0374| CTL-4100| Intuos S| **[FW ISSUE](https://github.com/linuxwacom/xf86-input-wacom/wiki/Known-Issues#android-misdetect)** 3rd-generation (USB interface)| 4.10| 2.6.30| 0.30 |
| 056a:0375| CTL-6100| Intuos M| **[FW ISSUE](https://github.com/linuxwacom/xf86-input-wacom/wiki/Known-Issues#android-misdetect)** 3rd-generation (USB interface)| 4.10| 2.6.30| 0.30 |
| 056a:0376| CTL-4100WL| Intuos BT S| **[FW ISSUE](https://github.com/linuxwacom/xf86-input-wacom/wiki/Known-Issues#android-misdetect)** 3rd-generation (USB interface)| 4.10| 2.6.30| 0.30 |
| 056a:0378| CTL-6100WL| Intuos BT M| **[FW ISSUE](https://github.com/linuxwacom/xf86-input-wacom/wiki/Known-Issues#android-misdetect)** 3rd-generation (USB interface)| 4.10| 2.6.30| 0.30 |
| 056a:037a| CTL-472 | One by Wacom (s) | 2nd-generation | 4.16 | 2.6.30 | 0.28 |
| 056a:037b| CTL-672 | One by Wacom (m) | 2nd-generation | 4.16 | 2.6.30 | 0.28 |
| 056a:037c| DTK-2420/DTK-2421| Cintiq Pro 24| pen-only model| 4.12 | 2.6.30 | 0.28 |
| 056a:037d| DTH-2452|| pen sensor| 4.10| 2.6.30| 0.28 |
| 056a:037e| DTH-2452|| touch sensor| 4.10| 2.6.30| 0.29 |
| 056a:0382| DTK-2451||| 4.10| 2.6.30| 0.28 |
| 056a:0390| DTK-1660| Cintiq 16| | 4.10| 2.6.32| 0.33 |
| 056a:0392| PTH-460| Intuos Pro Small|2nd-generation (USB interface)| 4.11| 2.6.32| 0.43 |
| 056a:0396| DTK-1660E| Cintiq 16| | 4.10| 2.6.32| 0.43 |
| 056a:03a6| DTC133| Wacom One Creative Pen Display|| 4.10| 2.6.32| 1.3 |
| 056a:03aa| DTH-W1620| Mobile Studio Pro 16|pen sensor | 4.10| 2.6.32| 0.45 |
| 056a:03ac| DTH-W1620| Mobile Studio Pro 16|touch sensor | 4.10| 2.6.32| 0.45 |
| 056a:03b2| DTH167 | Cintiq Pro 16| pen sensor| 4.11| 3.7| 1.13 |
| 056a:03b3| DTH167 | Cintiq Pro 16| touch sensor| 4.11| 3.7| 1.13 |
| 056a:03C0| DTH271 | Cintiq Pro 27| pen/touch sensor| 5.19| 3.7| 2.5 |
| 056a:03C4| DTH172 | Cintiq Pro 17| pen/touch sensor| 5.19| 3.17| 2.9.0 |
| 056a:03c5| CTL-4100WL| Intuos BT S| **[FW ISSUE](https://github.com/linuxwacom/xf86-input-wacom/wiki/Known-Issues#android-misdetect)** 3rd-generation (USB interface)| 4.10| 3.7| 1.13 |
| 056a:03c7| CTL-6100WL| Intuos BT M| **[FW ISSUE](https://github.com/linuxwacom/xf86-input-wacom/wiki/Known-Issues#android-misdetect)** 3rd-generation (USB interface)| 4.10| 3.7| 1.13 |
| 056a:03cb| DTH134| Wacom One 13|pen/touch sensor| 4.11| 3.17| 2.8 |
| 056a:03ce| DTC121| Wacom One 12|pen sensor| 4.11| 3.17| 2.8 |
| 056a:03d0| DTH227 | Cintiq Pro 22| pen/touch sensor| 5.19| 3.17| 2.9.0 |
| 056a:03dc| PTH-460| Intuos Pro Small|2nd-generation (USB interface)| 4.11| 3.7| 2.5 |
| 056a:03e6| DTK168 | Wacom Cintiq 16 | | 5.19| 4.11 | 2.16.0 |
| 056a:03e7| DTK246 | Wacom Cintiq 24 | | 5.19| 4.11 | 2.16.0 |
| 056a:03ee| DTK168E | Wacom DTK168E  | | 5.19| 4.11 | 2.16.0 |
| 056a:03ef| DTK246E | Wacom DTK246E | | 5.19| 4.11 | 2.16.0 |
| 056a:03ec| DTH134| DTH134|pen/touch sensor| 4.11| 3.17| 2.9 |
| 056a:03ed| DTC121| DTC121|pen sensor| 4.11| 3.17| 2.9 |
| 056a:03f0| DTH135| Movink|pen/touch sensor|6.8| 4.5| 2.12.0 |
| 056a:03f5| PTK470 | Intuos Pro Small |3rd-gen (USB interface)|6.12| 4.18| 2.15.0 |
| 056a:03f7| PTK670 | Intuos Pro Medium |3rd-gen (USB interface)|6.12| 4.18| 2.15.0 |
| 056a:03f9| PTK870 | Intuos Pro Large |3rd-gen (USB interface)|6.12| 4.18| 2.15.0 |
| 056a:03fd| DTH246 | Wacom Cintiq 24 touch | | 5.19| 4.11 | 2.16.0 |
| 056a:03ff| DTH246E | Wacom DTH246E | | 5.19| 4.11 | 2.16.0 |
| 056a:0401| PTK870 | Intuos Pro Large |3rd-gen (USB interface)|6.12| 4.18| 2.15.0 |
| 056a:040f| DTC141| Wacom One 14|pen sensor| 4.11| 4.18| 2.17.0 |
| 056a:0423| DTH142| Wacom DTH142|pen/touch sensor| 4.11| 4.18| 2.17.0 |
| 056a:0428| DTH142E| Wacom DTH142E|pen/touch sensor| 4.11| 4.18| 2.17.0 |
| WCOM0008||||||
| WCOM4000||||||
| WCOM501D|||||||

* \* Excluding Linux 2.6.36 and 2.6.37
* † Touch features of tablet unavailable prior to 2.6.38
* ‡ Touch features of tablet unavailable on 2.6.36

## Bluetooth Peripherals

| Device ID| Model Number| Model Name| Notes| Linux| input-wacom| libwacom|
|-|-|-|-|-|-|-|
|0531:0101| CTC4110WL| Wacom One Pen tablet small| | | |
|0531:0103| CTC6110WL| Wacom One Pen tablet medium| | | |
|056a:0081| CTE-630BT| Graphire Wireless (6x8)|| 2.6.31| 3.17| 0.1 |
|056a:00bd| PTK-540WL| Intuos4 Wireless|| 2.6.35| 3.17| 0.5 |
|056a:0360| PTH-660| Intuos Pro medium| 2nd-generation (Bluetooth interface)| 4.11| 3.17| 0.26 |
|056a:0361| PTH-860| Intuos Pro large| 2nd-generation (Bluetooth interface)| 4.11| 3.17| 0.26 |
|056a:0377| CTL-4100WL| Intuos BT S| 3rd-generation (Bluetooth interface)| 4.17| 3.17| 0.30 |
|056a:0379| CTL-6100WL| Intuos BT M| 3rd-generation (Bluetooth interface)| 4.17| 3.17| 0.30 |
|056a:0393| PTH-460| Intuos Pro small| 2nd-generation (Bluetooth interface)| 4.11| 3.17| 0.43 |
|056a:03c6| CTL-4100WL| Intuos BT S| 3rd-generation (Bluetooth interface)| 4.17| 3.17| 0.30 |
|056a:03c8| CTL-6100WL| Intuos BT M| 3rd-generation (Bluetooth interface)| 4.17| 3.17| 0.30 |
|056a:03dd| PTH-460| Intuos Pro small| 2nd-generation (Bluetooth interface)| 4.11| 3.17| 2.5 |
|056a:03f6| PTK470 | Intuos Pro Small |3rd-gen (Bluetooth interface)|6.12| 4.18| 2.15.0 |
|056a:03f8| PTK670 | Intuos Pro Medium |3rd-gen (Bluetooth interface)|6.12| 4.18| 2.15.0 |
|056a:03fa| PTK870 | Intuos Pro Large |3rd-gen (Bluetooth interface)|6.12| 4.18| 2.15.0 |
## Tablet PCs

| ID| Model Number(s)| Model Name(s)| Note| Linux| input-wacom | libwacom|
|-|-|-|-|-|-|-|
| 056a:0090||Xplore iX104| pen only| 2.6.28| 2.6.30| 0.6 |
| 056a:0093||HP Pavilion tx2690e0| pen & single-finger touch| 2.6.28| 2.6.30| 0.6 |
| 056a:0097||| pen only| 3.1| 2.6.30|
| 056a:009a||| pen & single-finger touch| 2.6.28| 2.6.30|
| 056a:009f|||| 2.6.33| 2.6.30|
| 056a:00e2||HP Pavilion dv6| pen & two-finger touch| 2.6.33| 2.6.30| 0.25 |
| 056a:00e3||HP Touchsmart tm2| two-finger touch only| 2.6.33| 2.6.30| 0.5 |
| 056a:00e5|||| 3.5| 2.6.36| 0.7 |
| 056a:00e6||Lenovo ThinkPad X220 / X230T| pen & two-finger touch| 2.6.39| 2.6.30| 0.5 |
| 056a:00ec||Samsung Series 7 Slate / Lenovo ThinkPad S1 Yoga 12|| 3.2| 2.6.38| 0.8 |
| 056a:00ed|||| 3.6| 2.6.38| 0.6 |
| 056a:00ef|||| 3.6| 2.6.38| 0.6 |
| 056a:0100|||| 3.8| 2.6.30*| 0.7 |
| 056a:0101|||| 3.8| 2.6.30*| 0.7 |
| 056a:0104||Cube i7 Stylus|| 3.17 | 3.17 | 0.25 |
| 056a:010d|||| 3.9| 2.6.30*| 0.7.1 |
| 056a:010e||Fujitsu T732|| 3.12| 2.6.38| 0.25 |
| 056a:010f|||| 3.12| 2.6.30*| 0.08 |
| 056a:0114||Lenovo ThinkPad Helix 2 / Lenovo ThinkPad Tablet 10|| 3.17| 3.17| 0.21 |
| 056a:0116|||| 3.16| 2.6.30| 0.10 |
| 056a:0117||Panasonic CF-C7|| 3.16| 2.6.30| 0.25 |
| 056a:0124||Fujitsu ARROWS Tab Q55/M||3.17|3.17|0.25|
| 056a:012c|||| 3.18| 2.6.30| 0.10 |
| 056a:0307| DTH-A1300| Cintiq Companion Hybrid| pen/pad sensor| 3.13| 2.6.38| 0.9 |
| 056a:0309| DTH-A1300| Cintiq Companion Hybrid| touch sensor| 3.13| 2.6.38| 0.22 |
| 056a:030a| DTH-W1300| Cintiq Companion| pen/pad sensor| 3.18| 2.6.38| 0.11 |
| 056a:030c| DTH-W1300| Cintiq Companion| touch sensor| 3.18| 2.6.38| 0.22 |
| 056a:0325| DTH-W1310| Cintiq Companion 2| pen/pad sensor| 4.4| 2.6.38| 0.17 |
| 056a:0326| DTH-W1310| Cintiq Companion 2| touch sensor| 4.4| 2.6.38| 0.22 |
| 056a:034a| DTH-W1320| MobileStudio Pro 13| touch sensor| 4.10| 2.6.30| 0.23 |
| 056a:034b| DTH-W1620| MobileStudio Pro 16| touch sensor| 4.10| 2.6.30| 0.23 |
| 056a:034d| DTH-W1320| MobileStudio Pro 13| pen/pad sensor| 4.10| 2.6.30| 0.23 |
| 056a:034e| DTH-W1620| MobileStudio Pro 16| pen/pad sensor| 4.10| 2.6.30| 0.23 |
| 056a:0398| DTH-W1321| MobileStudio Pro 13| pen/pad sensor| 5.4| 2.6.30| 1.2? |
| 056a:0399| DTH-W1621| MobileStudio Pro 16| pen/pad sensor| 5.3| 2.6.30| 1.2? |
| 056a:039a| DTH-W1321| MobileStudio Pro 13| touch sensor| 4.10| 2.6.30| 1.2? |
| 056a:039b| DTH-W1621| MobileStudio Pro 16| touch sensor| 4.10| 2.6.30| 1.2? |
| 056a:03aa| DTH-W1620| MobileStudio Pro 16| pen/pad sensor| 5.5?| 2.6.32| 1.2? |
| 056a:03ac| DTH-W1620| MobileStudio Pro 16| touch sensor| 4.10| 2.6.32| 1.2? |
| 056a:4001|||| 3.8| 2.6.30*|
| 056a:4004|||| 3.16| 2.6.30*| 0.10 |
| 056a:4800||| | 3.17 | 3.17 | 0.15 |
| 056a:4807|| Dell Latitude 11 5175 | | 3.17 | 3.17 | 0.31 |
| 056a:4809|| Dell Venue 8 Pro 5855 | | 3.17 | 3.17 | 0.26 |
| 056a:4814|| HP Elite x2 1012 G1 | | 3.17 | 3.17 | 0.25 |
| 056a:481a|| HP EliteBook x360 1030 G2 | | 3.17 | 3.17 | 0.26 |
| 056a:4822|| Dell XP 12 9250 | | 3.17 | 3.17 | 0.26 |
| 056a:4824|| Dell Venue 8 Pro 5855 | | 3.17 | 3.17 | 0.26 |
| 056a:4831|| Dell XPS 13 9365 | | 3.17 | 3.17 | 0.27 |
| 056a:484c|| Dell Latitude 5285 | | 3.17 | 3.17 | 0.26 |
| 056a:485e|| HP Elite x2 1012 G2 | | 3.17 | 3.17 | 0.30 |
| 056a:5000|||| 3.16| 2.6.30*| 0.10 |
| 056a:5002|| Fujitsu T904|| 3.16| 2.6.30*| 0.10 |
| 056a:5010|| Lenovo ThinkPad T550 || 3.17| 2.6.30*| 0.26 |
| 056a:5013|| Toshiba dynabook KIRA L93/39M|| 3.17| 3.17| 0.25 |
| 056a:5014|| Lenovo ThinkPad Helix 2 || 3.17 | 3.17 | 0.25 |
| 056a:503e|| Lenovo ThinkPad X1 Yoga|| 3.17| 3.17| 0.25 |
| 056a:503f|| Lenovo ThinkPad X1 Yoga|| 3.17| 3.17| 0.25 |
| 056a:5040|| Lenovo ThinkPad X1 Yoga|| 3.17| 3.17| 0.23 |
| 056a:5044|| Lenovo Thinkpad Yoga 260|| 3.17| 3.17| 0.25 |
| 056a:5048|| Lenovo Thinkpad Yoga 260|| 3.17| 3.17| 0.25 |
| 056a:504a|| Lenovo ThinkPad P40 Yoga || 3.17 | 3.17 | 0.19 |
| 056a:5090|| Lenovo ThinkPad Yoga 260 || 3.17 | 3.17 | 0.28 |
| 056a:5099|| Lenovo MIIX 720-12IKB|| 3.17 | 3.17 | 0.28 |
| 056a:509d|| Lenovo ThinkPad Yoga 370|| 3.17 | 3.17 | 0.28 |
| 056a:50b4|| Lenovo ThinkPad X1 Yoga 2nd|| 3.17 | 3.17 | 0.29 |
| 056a:50b6|| Lenovo ThinkPad X1 Yoga 2nd|| 3.17 | 3.17 | 0.28 |
| 056a:50b8|| Lenovo ThinkPad X1 Yoga 2nd|| 3.17 | 3.17 | 0.28 |
| 056a:50f1|| Lenovo Yoga 720|| 3.17 | 3.17 | 0.28 |
| 056a:50f8|| Lenovo Yoga 720|| 3.17 | 3.17 | 0.28 |
| 056a:50fd|| Lenovo Yoga 720|| 3.17 | 3.17 | 0.31 |
| 056a:5110|| Lenovo Yoga 920|| 3.17 | 3.17 | 0.28 |
| 056a:5146|| Lenovo ThinkPad X1 Yoga 3rd || 3.17 | 3.17 | 0.30 |
| 056a:51f6|| Lenovo ThinkPad L13 Yoga 2nd AMD|| | | |
| 056a:5182|| Lenovo Yoga Book C930|| | | |
| 17ef:6004|||| 2.6.38 | 2.6.30|
| 2d1f:0012|| Acer Spin 11 CP311 || ? | N/A |
| FUJ02E9||||||
| FUJ02E5||||||
| FUJ02E7||||||
| PNP0501||||||
| WACF004|| Lenovo Thinkpad X61t (probably more) | Penabled ? | 2.6.? ||
| WACF008||||||
| WACF009||||||
| WACF00A||||||
| WACF00C||||||
| WACF00E||||||
| WACF010||||||
| WACF401||||||
| WACF402||||||
| WACM0001||||||
| WACM0002||||||
| WACOM||||||
| WCOM0007||