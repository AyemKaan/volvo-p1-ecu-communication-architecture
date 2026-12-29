<!--
  ============================================================================
  Volvo P1 (C30 / S40 / V50 / C70) Multi-ECU Communication Architecture (TR)
  Author  : Kaan Yıldırım (Ayem Kaan Yildirim)
  Website : https://kaanyildirim.com/
  Repo    : https://github.com/AyemKaan/volvo-p1-ecu-communication-architecture
  Copyright (C) 2026 Kaan Yıldırım (Ayem Kaan Yildirim) — Licensed under GNU GPL-3.0
  SPDX-License-Identifier: GPL-3.0-or-later
  GPL-3.0 Sec. 7(b): Mandatory attribution — retain Kaan Yıldırım, https://kaanyildirim.com/ & https://github.com/AyemKaan/volvo-p1-ecu-communication-architecture in all copies, UIs & forks.
  ============================================================================
-->

# Volvo P1 (C30 / S40 / V50 / C70) — Çoklu-ECU Haberleşme Mimarisi

**Dil / Language:** [English (`README.md`)](../README.md) · **Türkçe (bu doküman)** · **Lisans:** [GNU GPL-3.0](../LICENSE) + [NOTICE (Madde 7(b))](../NOTICE)

Bu doküman, **Volvo P1 platformundaki (`C30 / S40 / V50 / C70`)** elektronik kontrol ünitelerinin fabrika çalışma mimarisini anlatır: Delphi **`PJB_A` (`31254749`)** çift çekirdekli **CEM (`0x50`) / CEML (`0x40`)** merkezi ağ geçidi, **DIM (`0x51`, `31296236`)** gösterge paneli, **BCM (`0x01`)** ABS/DSTC beyni, **ECM (`0x11`, Bosch `EDC16C34` / `MPC562`)** motor beyni, **LIN** alt hatları ve **`ICM / IAM / AUD` `MOST` fiber optik multimedya halkası**.

> [!NOTE]
> **Yalnızca Fabrika Çalışma Mimarisi:** Bu doküman araç ağının **OEM çalışma yapısını** açıklar. Hiçbir firmware dökümü, kişisel araç verisi veya yazılım/modlama rehberi içermez.

---

## 1. Tam Araç Haberleşme Topolojisi ve `CEM` Çift İşlemci Mimarisi

Volvo P1 platformunda **CEM (`Central Electronic Module`)**, tek bir Delphi **`PJB_A` (`31254749`)** anakartı üzerinde **`250 kbps` dahili CAN** hattıyla birbirine bağlı **iki ayrı `MC9S12XDT256`** mikrodenetleyicisinden oluşur ve araçtaki **6 haberleşme katmanının tamamını** yönetir:

- **`CEM 0x50` (Ana / HS-CAN & Ön Gövde):** `8 MHz` kristal (`SYNR=4, REFDV=0` → **`40 MHz` BUSCLK**), 3 aktif CAN denetleyicisi (`HS 500k`, `MS 125k`, `Inter-MCU 250k`) + 2 × **`9.615 bps` LIN** (`SCI1` / `SCI0`). Kontak açıkken güç aktarma ağ geçidini, araç konfigürasyonunu (`CarConfig`), immobilizer/güvenlik doğrulamasını ve ön aydınlatma MOSFET/PWM çıkışlarını yönetir.
- **`CEML 0x40` (Alt / LS-CAN & 7/24 Uyku Bekçisi):** `4 MHz` kristal (`SYNR=8, REFDV=0` → **`36 MHz` BUSCLK**; kontak kapalıyken `PLLSEL=0` → **`2 MHz` düşük güç BUSCLK**), 2 aktif CAN denetleyicisi (`MS 125k`, `Inter-MCU 250k`) + 1 × **`9.615 bps` LIN** (`SCI1`) + 1 × **`11.364 bps` RF/seri hat** (`SCI0`). Araç uyurken düşük akımla uzaktan kumandayı dinler, **`SCL` direksiyon kilidini**, alarm sirenini, arka fren lambalarını ve iç ambiyansı sürer.
- **Paralel `MS-CAN` Bağlantısı:** Hem `CEM 0x50` (`MSCAN0`) hem de `CEML 0x40` (`MSCAN0`) aynı **`125 kbps` MS-CAN** hattına (OBD Pin 3/11) paralel bağlıdır; ikisi de doğrudan `DIM`, `DDM/PDM`, `CCM`, `SRS`, `PAM` ve `ICM` ile haberleşebilir.

```mermaid
flowchart TB
    OBD["OBD-II Soketi<br/>Pin 6/14: HS-CAN 500k | Pin 3/11: MS-CAN 125k<br/>OBD-II (0x7DF/0x7E0) + D2-on-CAN (0x000FFFFE)"]

    subgraph HS["1. HS-CAN — 500 kbps (Motor / Şasi / Güvenlik)"]
        ECM["ECM 0x11/0x7A (EDC16C34)<br/>Çift TouCAN_A + TouCAN_B"]
        BCM["BCM 0x01 (ABS/DSTC)<br/>Tekerlek Hızı & Geçerlilik"]
        EPS["EPS 0x30 (Direksiyon)"]
        SWM["SWM 0x49/0x48 (Kollar & Direksiyon)"]
        ADM["ADM 0x0B (Eolys)"]
        HS_OPT["Opsiyonel: TCM 0x6E / SAS 0x02 / DEM 0x1A"]
    end

    subgraph PJB["Delphi PJB_A (31254749) — Çift MC9S12XDT256 Merkezi Ağ Geçidi"]
        CEM["CEM 0x50 (40 MHz PLL)<br/>MSCAN4: HS 500k | MSCAN0: MS 125k<br/>MSCAN1: Inter-MCU 250k<br/>SCI1/SCI0: LIN 1 & LIN 2 (9615 bps)<br/>113 Otomatik Gateway Rotası"]
        CEML["CEML 0x40 (36 MHz / 2 MHz Uyku)<br/>MSCAN2: Inter-MCU 250k | MSCAN0: MS 125k<br/>SCI1: LIN 3 (9615 bps)<br/>SCI0: RF Seri (11364 bps)<br/>3 Otomatik Gateway Rotası"]
        CEM <-->|"2. Dahili PCB Inter-MCU CAN<br/>250 kbps (4 x 8B Ortak Köprü)<br/>OBD soketine ÇIKMAZ"| CEML
    end

    subgraph MS["3. MS-CAN — 125 kbps (Gövde / Konfor / Gösterge)"]
        DIM["DIM 0x51 (31296236)<br/>MC9S12HZ256 | 4 TX / 33 RX"]
        CCM["CCM 0x29 (Klima)"]
        DDM["DDM 0x43 / PDM 0x45<br/>(Kapılar & Ayna Lambaları)"]
        SRS["SRS 0x58 (Hava Yastığı)"]
        PAM["PAM 0x63 (Park Sensörü)"]
        ICM["ICM 0x54 (Ekran / MOST Gateway)"]
        MS_OPT["Opsiyonel: KVM 0x57 / PSM 0x2E"]
    end

    subgraph LIN["4. 4x Seri / LIN Hattı (Master: CEM & CEML)"]
        LIN1["CEM LIN 1 (SCI1, 9615 bps, 13 çerçeve)<br/>WMM (Silecek) · RSM (Yağmur/Far) · ACM (Şarj)"]
        LIN2["CEM LIN 2 (SCI0, 9615 bps, 8 çerçeve)<br/>Yardımcı Ön/Kabin Alt Modüller"]
        LIN3["CEML LIN 3 (SCI1, 9615 bps, 15 çerçeve)<br/>SCL (Direksiyon Kilidi) · SCM (Siren) · MMS"]
        SER4["CEML Seri 4 (SCI0, 11364 bps)<br/>RF Kumanda Alıcısı (RFR)"]
    end

    subgraph MOST["5. MOST Fiber Optik Halka (~22.5 Mbps)"]
        IAM["IAM 0x72 (Ses / CD / USB)"]
        AUD["AUD 0x6D (Harici Amfi)"]
        MOST_OPT["Opsiyonel: SUB / PHM / MMM"]
    end

    HW["6. Doğrudan Donanım Katmanı<br/>MOSFET / PWM / Şönt Akım ADC<br/>(Farlar, Sinyaller, Fren, İç Aydınlatma)"]

    OBD <--> HS
    OBD <--> MS
    HS <--> CEM
    CEM <--> MS
    CEML <--> MS
    CEM <--> LIN1
    CEM <--> LIN2
    CEML <--> LIN3
    CEML <--> SER4
    ICM <-->|"MS-CAN ↔ MOST Köprüsü"| IAM
    IAM <--> AUD
    AUD <--> MOST_OPT
    CEM --> HW
    CEML --> HW
```

### Doğrulanmış MSCAN, Saat ve Seri/LIN Denetleyici Ayarları

| Modül | Saat / PLL | Denetleyici | Zamanlama (`BTR` / `SBR`) | Hız | Bağlı Hat |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CEM `0x50`** | `8 MHz` → **`40 MHz`** (`SYNR=4, REFDV=0`) | `MSCAN4` | `BTR0=0x40, BTR1=0x2B` | **500 kbps** | HS-CAN (OBD 6/14) |
| **CEM `0x50`** | `8 MHz` → **`40 MHz`** | `MSCAN0` | `BTR0=0xC3, BTR1=0x49` | **125 kbps** | MS-CAN (OBD 3/11) |
| **CEM `0x50`** | `8 MHz` → **`40 MHz`** | `MSCAN1` | `BTR0=0x41, BTR1=0x49` | **250 kbps** | Dahili Inter-MCU (`↔ CEML`) |
| **CEM `0x50`** | `40 MHz` BUSCLK | `SCI1` (`LIN 1`) | `SBR=260`, Break `391` | **9.615 bps** | `13` çerçeve (`WMM`/`RSM`/`ACM`) |
| **CEM `0x50`** | `40 MHz` BUSCLK | `SCI0` (`LIN 2`) | `SBR=260`, Break `391` | **9.615 bps** | `8` çerçeve (yardımcı LIN) |
| **CEML `0x40`** | `4 MHz` → **`36 MHz`** (`SYNR=8`) / **`2 MHz` uyku** | `MSCAN0` | `BTR0=0xC1, BTR1=0x49` | **125 kbps** | MS-CAN (OBD 3/11, paralel) |
| **CEML `0x40`** | `4 MHz` → **`36 MHz` / `2 MHz`** | `MSCAN2` | `BTR0=0x40, BTR1=0x49` | **250 kbps** | Dahili Inter-MCU (`↔ CEM`) |
| **CEML `0x40`** | `36 MHz` / `2 MHz` BUSCLK | `SCI1` (`LIN 3`) | `SBR=234`/`13`, Break `352`/`20` | **9.615 bps** | `15` çerçeve (`SCL`/`SCM`/`MMS`) |
| **CEML `0x40`** | `36 MHz` / `2 MHz` BUSCLK | `SCI0` (`Seri 4`) | `SBR=198`/`11` | **11.364 bps** | RF Kumanda (`RFR`) / seri hat |
| **DIM `0x51`** | `16 MHz` (`8 MHz` MSCAN) | `MSCAN0` | `BTR0=0xC3, BTR1=0x49` | **125 kbps** | MS-CAN (`4` TX / `33` RX) |

> **`CEML 0x40` Uyku Modunda Hız Sabitlemesi:** Araç kilitlenip kontak kapandığında `CEML` güç tüketimini düşürmek için PLL'i kapatıp `36 MHz` yerine **`2 MHz`** saatle çalışır; dahili bölücü tabloları `SCI0/SCI1` oranlarını otomatik değiştirerek (`234→13` ve `198→11`) hem uyku hem uyanık modda **`9.615 bps`** ve **`11.364 bps`** hızlarını kesintisiz korur.

### Diyagnostik Protokol Katmanları

| Katman | CAN ID / Yön | Kapsam |
| :--- | :--- | :--- |
| **Standart `OBD-II`** | `11-bit` `0x7DF` / `0x7E0 ↔ 0x7E8` (HS-CAN) | Yalnızca `ECM` emisyon, canlı PID (`0x01`), Mode `03`/`04` DTC |
| **Volvo `D2-on-CAN`** | `29-bit` `0x000FFFFE` istek (HS + MS) | Tüm modüller: kimlik (`0xB9`), DTC okuma/silme (`0xAE`/`0xAF`), konfigürasyon okuma (`0xB9 0xFC`). `ICM (0x54)`, `MOST` halkasındaki `IAM (0x72)` ve `AUD (0x6D)` yanıtlarını `MS-CAN`'a köprüler. |

---

## 2. `CEM 0x50 ↔ CEML 0x40` Dahili PCB Inter-MCU Hattı (`250 kbps`)

İki `MC9S12XDT256` işlemci `PJB_A` PCB'si üzerinde **4 adet 8 baytlık (toplam 32 bayt)** dahili CAN çerçevesiyle ortak bir bellek köprüsü gibi haberleşir. Bu hat OBD-II soketine **çıkmaz**:

| Yön | CAN ID (29-bit) | Boyut | Taşınan İşlevsel Alan |
| :--- | :--- | :--- | :--- |
| **CEM → CEML** | `0x00000004` | `8 bayt` | Kontak/motor durumu, dış aydınlatma durumu, motor devri (`RPM`) |
| **CEM → CEML** | `0x00200004` | `8 bayt` | Çoğullanmış `CarConfig` verisi, filtrelenmiş araç hızı |
| **CEML → CEM** | `0x00100002` | `8 bayt` | İç kabin durumu, kilit/alarm geri bildirimi, `SCL` direksiyon kilidi ve aydınlatma durumu |
| **CEML → CEM** | `0x00300002` | `8 bayt` | Uyku/uyanma koordinasyonu, uzaktan kumanda olayları ve yardımcı gövde durumları |

---

## 3. Volcano İletişim Motoru, LIN Hatları ve Uçtan Uca Sinyal Akışları

Her iki `CEM` işlemcisi de gerçek zamanlı **Volcano** iletişim yığınını çalıştırır:

- **Otomatik Sinyal Ağ Geçidi (Toplam `116` Rota):** Ham telemetri (`RPM`, hız, sıcaklık, direksiyon/klima sinyalleri) uygulama koduna girmeden, çerçeve geldiği anda otomatik tabloyla kopyalanır.
- **Uygulama Seviyesi Sinyal Motoru (`SendSignal`):** Karar, zamanlama, güvenlik kilidi veya konfigürasyon gerektiren işlemler (aydınlatma, immobilizer, `CarConfig` yayını, silecek mantığı) periyodik veya olay tetikli 11 baytlık sinyal tanımlayıcılarıyla yürütülür.

### Otomatik Gateway Rota Dağılımı (`116` Rota)

| İşlemci | Toplam | Dağılım (Kaynak → Hedef) |
| :--- | :---: | :--- |
| **`CEM 0x50`** | **`113`** | `HS-CAN → MS-CAN` (**71**) · `MS-CAN → HS-CAN` (**25**) · `Inter-MCU → HS-CAN` (**6**) · `LIN 2 → MS-CAN` (**6**) · `HS-CAN → Inter-MCU` (**4**) · `MS-CAN → Inter-MCU` (**1**) |
| **`CEML 0x40`** | **`3`** | `Inter-MCU → MS-CAN` (**3**) |

### Volcano LIN Master Çerçeve Tabloları (Toplam `36` Çerçeve)

| Hat | Hız | Yön | LIN ID (Protected PID) | DLC | Bağlı Alt Modüller |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`CEM LIN 1`** (`SCI1`) | `9.615 bps` | **TX (`5`)** | `0x22(E2)`, `0x30(F0)`, `0x31(B1)`, `0x32(32)`, `0x35(F5)` | `4, 8, 8, 8, 8` | `WMM` (Silecek), `RSM` (Yağmur/Far), `ACM` (Şarj) |
| **`CEM LIN 1`** (`SCI1`) | `9.615 bps` | **RX (`8`)** | `0x01(C1)`, `0x20(20)`, `0x21(61)`, `0x23(A3)`, `0x36(76)`, `0x37(37)`, `0x3C(3C)`, `0x3F(BF)` | `2, 4, 4, 4, 8, 8, 8, 8` | `WMM`, `RSM`, `ACM` geri bildirim |
| **`CEM LIN 2`** (`SCI0`) | `9.615 bps` | **TX (`2`)** | `0x20(20)`, `0x3C(3C)` | `4, 8` | Yardımcı ön/kabin alt modüller |
| **`CEM LIN 2`** (`SCI0`) | `9.615 bps` | **RX (`6`)** | `0x01(C1)`, `0x02(42)`, `0x31(B1)`, `0x33(73)`, `0x34(B4)`, `0x35(F5)` | `2, 2, 8, 8, 8, 8` | Yardımcı sensör durumları |
| **`CEML LIN 3`** (`SCI1`) | `9.615 bps` | **TX (`5`)** | `0x01(C1)`, `0x04(C4)`, `0x05(85)`, `0x24(64)`, `0x28(A8)` | `2, 2, 2, 8, 8` | `SCL` (Direksiyon Kilidi), `SCM` (Siren), `MMS` |
| **`CEML LIN 3`** (`SCI1`) | `9.615 bps` | **RX (`10`)** | `0x13(D3)`, `0x15(55)`, `0x25(25)`, `0x30(F0)`, `0x31(B1)`, `0x32(32)`, `0x33(73)`, `0x34(B4)`, `0x35(F5)`, `0x39(39)` | `2, 8, 4, 8, 8, 8, 8, 8, 8, 8` | `SCL`, `SCM`, `MMS` geri bildirim |

### 5 Adım Adım Gerçek Araç Sinyal Akışı (Uçtan Uca)

1. **Kontak Açma, `SCL` ve İmmobilizer Marş İzni:** Anahtar transponderi / kumanda RF (`11.364 bps CEML SCI0`) → `CEML LIN 3` (`9.615 bps`) **`SCL`** direksiyon kilidini açar → `250 kbps Inter-MCU` (`0x00100002` / `0x00300002`) → `CEM 0x50` güvenlik doğrulaması → `500 kbps HS-CAN` (`0x1A200020` / `0x1BA0493C` / `0x1BE0493C`) ile `ECM 0x11`'e marş/yakıt izni verir.
2. **Direksiyon Kolu (`SWM`) → Sinyal / Selektör / Dörtlü:** `SWM 0x49` → `500k HS-CAN` → `CEM 0x50` flaşör mantığı → ön/arka sinyaller + `250k Inter-MCU` → `CEML` + `125k MS-CAN` → `DIM 0x51` oklar/tık sesi ve `DDM/PDM` ayna sinyalleri.
3. **Motor Devri, Hız ve Hararet Telemetrisi:** `ECM 0x11` + `BCM 0x01` (hız geçerlilik bayrağıyla) → `500k HS-CAN` → `CEM 0x50` otomatik gateway → `125k MS-CAN` (`0x09C050B8`, `0x1760E008`, `0x16801028`) → `DIM 0x51` ibreler ve LCD.
4. **Kumandadan Kilit Açma ve Karşılama Işığı:** Kumanda RF → `CEML SCI0 (11.364 bps)` → `CEML` uyanır (`2 → 36 MHz`) → `250k Inter-MCU` → `CEM 0x50` parklar + `CEML` iç/ayak altı aydınlatma rampası + `125k MS-CAN` (`0x13F041BA`) → `DDM/PDM` kapı kilitleri ve ayna altı Puddle LED.
5. **Yağmur/Far Sensörü (`RSM`) ve Ön Silecek (`WMM`):** `SWM 0x49` (HS-CAN `AUTO` modu) + `RSM` (`CEM LIN 1` RX, `9.615 bps`) → `CEM 0x50` karar rutini → `CEM LIN 1` TX ile **`WMM`** silecek motoru hız komutu ve kısa far çıkışı.

---

## 4. `BCM 0x01 ↔ CEM 0x50` ve `DIM 0x51 ↔ CEM 0x50 ↔ ECM 0x11` Çift Yönlü Akış

`DIM 0x51` ile `ECM 0x11` veya `BCM 0x01` arasında **doğrudan tek bir fiziksel kablo yoktur**. Bu iki hat (`500k HS-CAN ↔ 125k MS-CAN`) arasındaki trafiğin **%100'ü `CEM 0x50`** üzerinden taşınır.

```mermaid
flowchart LR
    subgraph HS["500 kbps HS-CAN"]
        BCM["BCM 0x01 (ABS / DSTC)"]
        ECM["ECM 0x11 (EDC16C34 - TouCAN_A + TouCAN_B)"]
        ADM["ADM 0x0B (Eolys)"]
    end

    CEM["CEM 0x50 (MSCAN4 500k / MSCAN0 125k / MSCAN1 250k)"]

    subgraph MS["125 kbps MS-CAN"]
        DIM["DIM 0x51 (Gösterge Paneli)"]
        CEML_MS["CEML 0x40 (MS-CAN)"]
    end

    BCM <-->|"0x02804026 / 0x1B2xxxxx / 0x1AE0092C"| CEM
    ECM <-->|"0x19A.. / 0x1AB.. / 0x1ED00002 / 0x00800006"| CEM
    BCM -.->|"Doğrudan HS-CAN (0x02804026)"| ECM
    CEM <-->|"12 MS-TX → DIM / 0x0C505226 & 0x1EF00066"| DIM
    CEM <-->|"250k Inter-MCU"| CEML_MS
    CEM <-->|"0x1A200020 / 0x1B700030 (Yakıt Seviyesi)"| ADM
```

### A. `BCM 0x01 (ABS / DSTC) ↔ CEM 0x50` (`500 kbps HS-CAN`)

- **Çift Çerçeveli Hız ve Geçerlilik (`BCM → CEM`):**
  - Birincil çerçeve **`0x02804026`**: **`0.01 km/h`** çözünürlüklü 16-bit araç hızı, birincil geçerlilik bayrağı ve fren/DSTC bitleri. **`ECM 0x11`** de bu çerçeveyi doğrudan `HS-CAN` üzerinden dinler (cruise control, hız limiti ve tork hesabı için).
  - İkincil çerçeve **`0x1B2xxxxx`**: ikincil hız geçerlilik bayrağı, ABS/DSTC uyarı lambaları ve yol bilgisayarı arıza metin kodları.
- **3 Örnekli Hız Filtreleme (`CEM`):** `CEM`, iki `BCM` geçerlilik kodunu doğrular, ardışık **3 hız örneğinin ortalamasını** alıp **`0.01 km/h` → `0.25 km/h` (`÷ 25`)** birimine çevirir ve eşzamanlı olarak **`DIM 0x51`** (`125k MS-CAN 0x1760E008`) ile **`CEML 0x40`** (`250k Inter-MCU 0x00200004`) tarafına yayınlar.
- **Üç Yollu `CarConfig` Yayını (`CEM → BCM`):** `CEM`, konfigürasyonu `HS-CAN 0x1AE0092C`, `MS-CAN 0x0E03D7F8` ve `Inter-MCU 0x00200004` üzerinden eşzamanlı yayınlar. **Lastik çevresi** ve **fren/DSTC tipi** burada taşındığından `BCM` kendi EEPROM kalibrasyonuyla uyuşmazlık tespit ederse `"Patinaj Önleme Servis Gerekli"` uyarısı üretir.

### B. `ECM 0x11 (Bosch EDC16C34 / MPC562)` Çift Paralel `TouCAN` Mimarisi

Tek bir `MPC562` TouCAN modülü yalnızca **16 donanım mesaj tamponuna (MB)** sahip olduğundan, `EDC16C34` aynı `500 kbps HS-CAN` hattında **iki TouCAN denetleyicisini paralel** çalıştırır (`21 RX + 10 TX` yuva):

| Denetleyici | Donanım Dağılımı | Öne Çıkan Çerçeveler |
| :--- | :--- | :--- |
| **`TouCAN_A`** | `6 TX + 10 RX = 16 MB` | TX: `0x00400021` (D2), `0x0090411E`, `0x09400004`, `0x18DAF110` (OBD-II), `0x19E00006`, `0x1B600002` • RX: `0x0100082C`, `0x0110483C`, `0x02804026 (BCM)`, `0x1B700030`, `0x18DA10F1`, `0x18DB33F1` |
| **`TouCAN_B`** | `4 TX + 11 RX = 15 MB` | TX: `0x00800006`, `0x0300410E`, `0x03800006`, `0x1ED00002` • RX: `0x000FFFFE` (D2), `0x1A200020`, `0x1AE0092C`, `0x1BA0493C`, `0x1BE0493C` |

- **`ECM → CEM → DIM` Telemetri:** Motor devri (`0x19Axxxxx → 0x09C050B8`), soğutma suyu sıcaklığı (`0x1ABxxxxx → 0x16801028`, `raw = °C + 60`), anlık yakıt/cruise/DPF (`0x1ED00002 → 0x15B04028` & `0x09C050B8`), MIL/kızdırma uyarıları (`0x00800006 → 0x03C3F7FC` & `0x1760E008`), şarj/yağ ikazları (`0x03800006`).
- **`DIM → CEM → ECM / ADM` Geri Bildirim:** `DIM` çerçeveleri (`0x0C505226` ve `0x1EF00066`) ile `CEML` gövde sinyalleri üzerinden **yakıt seviyesi**, **toplam kilometre**, **dış sıcaklık** ve **el freni / hidrolik seviyesi** `CEM` aracılığıyla `HS-CAN`'a (`0x0100082C`, `0x0110483C`, `0x1A200020`, `0x1B700030`, `0x1DE00020`) aktarılır; `ECM` DPF rejenerasyon takibi ve `ADM 0x0B` Eolys dozajlaması bu hattan beslenir.

---

## 5. `CEM` / `CEML` → `DIM 0x51` (`125 kbps MS-CAN`) ve Gösterge Paneli Mimarisi

`DIM 0x51` (`31296236`, `MC9S12HZ256`) üzerinde **`4` TX** ve **`33` RX** yuvası bulunur; gelen 29-bit CAN çerçeveleri lineer tarama yerine **9-bit Volcano RX hash tablosu** ile hızlıca çözümlenir:

- **`DIM` TX Çerçeveleri (`4`):** `0x00600009` (D2 diyagnostik yanıtı), `0x0C505226` (gösterge → `CEM` → `ECM`), `0x1BF00000` (MS-CAN gövde modülleri), `0x1EF00066` (km/yakıt → `CEM` → `ECM`/`ADM`).
- **`CEM 0x50 → DIM 0x51` (`11` abone + `1` gövde yayını):**
  - `0x03C3F7FC`, `0x043010B8`, `0x09C050B8` (13-bit RPM + geçerlilik), `0x0E03D7F8` (geri vites & çoğullanmış `CarConfig`), `0x1093F7FC` (VIN yayını), `0x1163F7FC` (`20×7B CarConfig` yayını), `0x15B04028` (yakıt/cruise/DPF/ABS), `0x16801028` (hararet, `raw - 60 = °C`), `0x1760E008` (11-bit hız `km/h * 4` + ABS geçerlilik), `0x18805048` (`SWM` direksiyon tuşları), `0x19F010FC` *(+ `0x1D604008` diğer gövde modülleri için)*.
- **`CEML 0x40 → DIM 0x51` (`7` abone + `1` gövde yayını):**
  - `0x065373BA`, `0x0A90F698`, `0x13F041BA` (`DDM/PDM` ayna altı Puddle LED dahil), `0x16124008`, `0x1AD10068`, `0x1E30104A`, `0x1F600008` *(+ `0x1A621000` diğer gövde modülleri için)*.
- **Fabrika Gösterge Davranışları:**
  - **ABS Hız Geçerlilik Kapısı:** `DIM`, `BCM`'den geçerli hız doğrulama kodu gelmedikçe hız ibresini `0 km/h` konumunda tutar.
  - **Fabrika Hararet İbresi Orta Platosu:** Sürücüyü küçük termostat dalgalanmalarıyla rahatsız etmemek için fabrika eğrisi `~74–110°C` / `~82–115°C` aralığında ibreyi sabit orta (`90°C`) konumunda kilitli tutar.

---

## 6. Aydınlatma ve Gövde Çıkış Mimarisi + Fiziksel Paralel Hat Sınırları

Araçtaki tüm dış ve iç aydınlatmalar **3 ayrı donanım sürücü katmanına** dağıtılır:

1. **`CEM 0x50` (Ön Aydınlatma & Geri Vites) — Akım Ölçümlü MOSFET PWM + SPI Yüksek Taraf Anahtar:**
   - **8 Kanal Donanım PWM (`PWMDTY0..7`):** Sol sinyal (ön+arka), sağ sinyal (ön+arka), sağ kısa far (bağımsız, akım ölçümlü), sol kısa far (bağımsız, akım ölçümlü), sol park/pozisyon (ön+arka), arka sis lambası (bağımsız — `CEM 0x50` üzerinde), sağ park/pozisyon + plaka lambaları ve 1 yedek kanal.
   - **SPI Akıllı Yüksek Taraf Güç Anahtarı:** Ön sis farları (sol+sağ tek kanal), uzun farlar/selektör (sol+sağ tek kanal), geri vites lambaları (sol+sağ tek kanal) ve silecek/yıkama/rezistans röleleri.
2. **`CEML 0x40` (Arka Fren & Kabin Aydınlatması) — PWM + Port Pinleri:**
   - Bağımsız **sol fren/stop** PWM, **sağ fren/stop** PWM, **kabin/gösterge gece dimmer reostası** PWM, **16-bit iç tavan yumuşak dimmer** PWM, **3. orta fren lambası (`CHMSL`)**, **ayak altı aydınlatma** (tavandan bağımsız pin) ve **iç tavan / torpido / bagaj ana besleme (`Battery Saver`)**.
3. **`DDM 0x43` / `PDM 0x45` (`125 kbps MS-CAN` Kapı Modülleri):**
   - **Yan ayna sinyalleri**, **ayna altı karşılama (Puddle) lambaları** ve **kapı uyarı / düğme aydınlatmaları** doğrudan kapı modülleri tarafından `MS-CAN` komutlarıyla sürülür.

### Delphi `PJB_A (31254749)` Üzerindeki 4 Fiziksel Paralel Bağlantı Kuralı

Kart ve tesisat üzerinde aşağıdaki 4 grup tek çıkış kanalına paralel bağlıdır:
1. **Ön + Arka Sinyal** her taraf için tek MOSFET paylaşır (Sol: `PWMDTY0`, Sağ: `PWMDTY1`).
2. **Sol + Sağ Ön Sis Farları** tek yüksek taraf anahtar kanalı paylaşır.
3. **Sol + Sağ Geri Vites Lambaları** tek yüksek taraf anahtar kanalı paylaşır.
4. **Arka Plaka + Sağ Park/Pozisyon** devresi `PWMDTY6` üzerinden paraleldir.

---

## 7. Teyp / Multimedya Ağı (`ICM 0x54` · `IAM 0x72` · `AUD 0x6D` · `MOST`) ve Yayınlar

```mermaid
flowchart LR
    SWM["SWM 0x49 (Direksiyon Ses / Medya Tuşları)"]
    CEM["CEM 0x50 (500k HS ↔ 125k MS Gateway)"]
    CEML["CEML 0x40 (Kontak / Uyku / Dimmer)"]
    CCM["CCM 0x29 (Çift Bölgeli ECC Klima)"]
    PAM["PAM 0x63 (Arka Park Sensörü)"]
    DIM["DIM 0x51 (Gösterge)"]

    subgraph MOST["MOST Fiber Optik Halka (~22.5 Mbps)"]
        ICM["ICM 0x54 (Ekran / Tuşlar / MOST Master & Ağ Geçidi)"]
        IAM["IAM 0x72 (CD / AM-FM Radyo / AUX-USB)"]
        AUD["AUD 0x6D (Harici Çok Kanallı Amfi → Hoparlörler)"]
    end

    SWM -->|"500k HS-CAN (0x1B4xxxxx)"| CEM
    CEM -->|"MS-CAN 0x18805048"| ICM
    CEM -->|"0x18805048"| DIM
    CEM -->|"0x1163F7FC (20x7B CarConfig) & 0x1093F7FC (VIN)"| ICM
    CEM -->|"0x1163F7FC & 0x1093F7FC"| DIM
    CEML -->|"125k MS-CAN (Kontak / Battery Saver / Dimmer)"| ICM
    CEML -->|"125k MS-CAN (Dimmer)"| CCM
    CCM -->|"125k MS-CAN (Sıcaklık / Fan / Hava Yönü)"| ICM
    PAM -->|"125k MS-CAN (Mesafe Grafiği & Park Uyarısı)"| ICM
    ICM <-->|"~22.5 Mbps MOST Fiber Optik (D2 Köprüsü dahil)"| IAM
    IAM <-->|"~22.5 Mbps MOST Fiber Optik"| AUD
    AUD <-->|"~22.5 Mbps MOST Fiber Optik"| ICM
```

- **Direksiyon Medya Tuşları (`SWM → CEM → ICM`):** `SWM 0x49` (`500k HS-CAN 0x1B4xxxxx`) tuş verileri `CEM` üzerinden otomatik olarak `125k MS-CAN 0x18805048` çerçevesiyle `ICM` ve `DIM`'e yönlendirilir.
- **`CarConfig` Yayını (`0x1163F7FC` MS-CAN / `0x1BA0493C` HS-CAN):** `140` baytlık araç konfigürasyonunu **`20 blok × 7 bayt`** (`Byte[0] = 1..20`) halinde `ICM`, `DIM` ve `CCM`'e yayınlar.
- **`VIN` Yayını (`0x1093F7FC` MS-CAN / `0x1BE0493C` HS-CAN):** 17 karakterlik şase bilgisini `3 × 8` baytlık paketlerle `ICM` (`MOST` hırsızlık doğrulaması) ve `DIM`'e yayınlar.
- **`MOST` Fiber Optik Halka (`~22.5 Mbps`):** `ICM 0x54`, **`MS-CAN ↔ MOST` ağ geçidi ve halka yöneticisidir**; OBD'den gelen `D2` teşhis sorgularını `IAM 0x72` (CD/radyo/AUX-USB) ve `AUD 0x6D` (harici amfi) modüllerine köprüler, `CCM` klima arayüzünü ve `PAM` park sensörü mesafe/ses uyarılarını yönetir.

### Multimedya İle İlgili `CarConfig` Parametreleri

| `CarConfig` Bayt | İşlevsel Parametre |
| :--- | :--- |
| **Bayt `12`** | Klima Kontrol Modülü (`CCM` / `ECC`) tipi |
| **Bayt `40`** | Ekran Dili (`DIM` + `ICM`) |
| **Bayt `53`** | Ses Sistemi profili (baz sistem vs. harici `MOST` amfili `AUD 0x6D` *High Performance* / *Premium*) |
| **Bayt `56`** | Bagaj Subwoofer (`SUB`) modülü |
| **Bayt `57`** | Arka Park Sensörü (`PAM`) ekran + ses entegrasyonu |
| **Bayt `87`** | Direksiyon Tuş Modülü (`SWM`) ses/cruise kontrolü |
| **Bayt `99`** | Infotainment Hırsızlık Koruması (`ITP`) durumu |

---

## Lisans ve Zorunlu Atıf (`GNU GPL-3.0 Madde 7(b)`)

- **Yazar:** [Kaan Yıldırım (Ayem Kaan Yildirim)](https://kaanyildirim.com/) · [GitHub](https://github.com/AyemKaan) · [Repo](https://github.com/AyemKaan/volvo-p1-ecu-communication-architecture)
- **Lisans:** Copyright (C) 2026 [Kaan Yıldırım](https://kaanyildirim.com/) — **GNU General Public License v3.0 (GPL-3.0)** (`SPDX-License-Identifier: GPL-3.0-or-later`). Bkz. [LICENSE](../LICENSE).
- **Zorunlu Atıf (`GNU GPL-3.0 Madde 7(b)`):** Bu dokümanın her türlü kopyasında, fork'unda veya türev çalışmasında **`Kaan Yıldırım`**, **`https://kaanyildirim.com/`** ve **`https://github.com/AyemKaan/volvo-p1-ecu-communication-architecture`** ibareleri görünür şekilde korunmalıdır. Bkz. [NOTICE](../NOTICE).
