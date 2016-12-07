Alat dan bahan:<br>
1. Raspberry Pi <br>
2. Transceiver MRF24J40 (yang penting IEEE 802.15.4 compliant)<br>
3. OS Raspbian terbaru<br>
4. Kabel LAN/Wi-Fi Dongle (buat SSH. Tapi kalo pake monitor trus ga perlu SSH ini diganti dengan monitor aja)<br>
5. Kopi item<br>

Langkah-langkah:
//skip instal OS raspbian ke micro sd card<br>
1. Install hal-hal berikut dengan command-command ini:<br>
```
sudo apt-get install libnl-3-dev libnl-genl-3-dev
```
<i>sudo apt-get install libnl-3-dev libnl-genl-3-dev<i><br>
<i>sudo apt-get install dh-autoreconf<i><br>

<br>
2. Buat overlay untuk driver MRF24J40. File <a href="#">ada disini</a>.<br>

<br>
3. Compile overlay itu dengan device tree compiler (dtc)<br>
<i>dtc -@ -O dtb -o mrf24j40.dtbo mrf24j40-overlay.dts<i></br>
Sejak raspbian versi berapa gitu, overlay udah ga pake kata "-overlay" lagi, dan jadi .dtbo, bukan .dtb.<br>

<br>