<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:090d16,50:0d2a4a,100:1f6feb&height=150&section=header&text=RAYA%20ISLAMI&fontSize=38&fontColor=e6edf3&animation=twinkling&fontAlignY=38&desc=Physics%20%40%20ITS%20%C2%B7%20Embedded%20Systems%20%26%20IoT%20Lab&descAlignY=62&descSize=15" alt="Header banner" />
  <br/>
  <a href="#telemetry"><code>[ Telemetry ]</code></a> ·
  <a href="#builds"><code>[ Builds ]</code></a> ·
  <a href="#hardware-specs"><code>[ Pinout & Specs ]</code></a> ·
  <a href="#connect"><code>[ Connect ]</code></a>
</div>

<br/>

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&pause=1200&color=58A6FF&center=true&vCenter=true&width=640&lines=booting+node%3A+esp32-super-mini...;interface%3A+spi-oled-ssd1331+%7C+i2c+sensors;power-rail%3A+tp4056+%2B+lipo+telemetry;field-work%3A+instrumentation+%26+solar+pumping" alt="Terminal status" />
</div>

---

### ⚡ Telemetry
<div align="center">
  <img src="https://komarev.com/ghpvc/?username=Islamianoraya&label=NODE%20VIEWS&color=1f6feb&style=for-the-badge" alt="Views" />
  <img src="https://img.shields.io/badge/BOARD-ESP32%20SUPER%20MINI-0d1117?style=for-the-badge&logo=espressif&logoColor=58a6ff" alt="ESP32" />
  <img src="https://img.shields.io/badge/AFFILIATION-ITS%20PHYSICS-0d1117?style=for-the-badge&color=0d2a4a" alt="ITS" />
</div>

---

### 🧩 Builds
- **Smartwatch Node (`ESP32 + SSD1331`)** — Eksperimen UI SPI, manajemen daya baterai LiPo, dan *enclosure* ringkas.
- **IoT Sensor & Logger** — Akuisisi data sensor, serial framing, dan catatan kalibrasi instrumen.
- **Solar & Irrigation Concepts** — Studi pompa fotovoltaik dan dokumentasi lapangan berbasis fisika terapan.

---

### 🎛️ Hardware Specs (Klik untuk Buka)

<details>
  <summary><strong>▸ ESP32 Super Mini × OLED SSD1331 (Draft Wiring)</strong></summary>
  <br/>

  | Signal | Role | Notes |
  | :--- | :--- | :--- |
  | `SCK / SCL` | SPI Clock | Sesuaikan dengan bus SPI aktif di sketch |
  | `MOSI / SDA` | SPI Data Out | Jalur data ke panel SSD1331 |
  | `CS / DC / RST` | Control Pins | Definisikan eksplisit di `config.h` |
  | `VBAT` | Power | Pantau *voltage divider* sebelum *deep sleep* |

</details>

<details>
  <summary><strong>▸ Power & Field Notes (TP4056 + LiPo)</strong></summary>
  <br/>

  - Pisahkan jalur *charging* dan beban saat pengujian arus puncak agar pembacaan ADC tidak *drop*.
  - Catat kapasitas sel (`mAh`), *cut-off*, dan suhu saat *stress test* di `README` tiap repo.

</details>

---

### 📡 Connect
<table>
  <tr>
    <td><a href="mailto:rayaislamiputraatmaja@gmail.com"><img src="https://img.shields.io/badge/EMAIL-1f6feb?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a></td>
    <td><a href="https://www.instagram.com/islamianoraya/"><img src="https://img.shields.io/badge/INSTAGRAM-161b22?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" /></a></td>
    <td><a href="https://www.tiktok.com/@islamianoraya/"><img src="https://img.shields.io/badge/TIKTOK-161b22?style=for-the-badge&logo=tiktok&logoColor=white" alt="TikTok" /></a></td>
  </tr>
</table>

<div align="center">
  <sub>Tip: klik bagian <code>Hardware Specs</code> di atas untuk melihat catatan teknis tanpa menggulir panjang.</sub>
</div>
