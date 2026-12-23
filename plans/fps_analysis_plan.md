# Playtest FPS Analizi, Redline v0.1.1 Entegrasyonu ve Faz-2 Optimizasyon Planı (RX 6700M)

## 1. Gerçek Playtest Karşılaştırması (Kendi RX 6700M Loglarınızdan)

Bilgisayarınızda hem son `vodka-rdna v1.5.0-pre.2` oturumunuzun ([launcher.log](file:///D:/Antigravity/VODKA/logs/launcher.log)) hem de yerel **`Redline v0.1.1`** oturumunuzun ([redline launcher.log](file:///C:/Users/Gokme/AppData/Roaming/app.porthub.redline/logs/launcher.log)) gerçek ölçümleri karşılaştırıldı:

| Metrik | `vodka-rdna v1.5.0-pre.2` *(1080p Quality, FSR 4 + NIS + XeSS 4x)* | `Redline v0.1.1` *(1440p Perf., FSR 4 + NIS + XeSS 3x)* | Anlamı |
| :--- | :---: | :---: | :--- |
| **Gerçek Baz FPS (dünya içi)** | **20.2 FPS medyan** *(18.0–22.9, ~49.5 ms)* | **25.3 FPS medyan** *(P90 29.2, Max 31.6, ~39.5 ms)* | **Redline 1440p çıkışta bile +%25 daha hızlı!** (1080p çıkışa alınca çok daha fazla kazanç var.) |
| **CPU Hazırlık (`prep_ms`)** | **3.39 ms** *(boşta)* | **2.2 – 2.8 ms** *(boşta)* | **Ryzen 7 5800H darboğaz değil.** Sınır **%100 RX 6700M GPU**. |
| **`AliasPool` VRAM** | **1,555 MB** | **474 MB** | **-1,081 MB VRAM kazancı!** (`LARP_ALIAS_TILED_AMD=1` RX 6700M’de kusursuz çalışıyor.) |
| **Toplam Kart VRAM (`card_mb`)** | **8,352 / 8,933 MB** | **6,284 / 9,426 MB** *(`refused=0, level=0`)* | **-2.07 GB VRAM rahatlaması** — 3.1 GB boş VRAM alanı! |
| **XeFG Pacing (`gap` / `clamped`)** | **`24.43 ms` (`%98.7 clamped`)** | **`39.8 ms` (`%99.5 clamped`, 1440p’de!)** | Her iki koşuda da **FSR 4 INT8 + NIS + yüksek FG yükü** 36 CU’yu tıkadığı için XeFG zamanlayıcısı deadline kaçırmış. |

---

## 2. Neden Umduğumuz FPS’e Ulaşamadı? (6 Kanıtlı Kök Neden)

1. **Çift Ağır AI Yükü (`FSR 4.1.2 INT8` + `XeSS 3x/4x`) + `NIS` Sharpening:**
   - RX 6700M (RDNA 2, 36 CU) üzerinde WMMA/XMX matris birimi yok. `FSR 4.1.2 INT8` (~5–8 ms) + `NIS` ekstra UAV compute geçişi (+1–2 ms) + `XeSS 4x` (3 nöral ara kare, `18.29 ms` scheduler) aynı anda GPU’yu tıkadı; `XeFG pacing` hedeflerinin **%98.7’si sıkıştırıldı (`clamped`)**.
2. **Yanlışlıkla Series S Varsayılanının Üstüne Çıkarılan 3 Ağır Ayar (`vodka-rdna` oturumunda):**
   - Log satırı: `bvh_quality medium (the title's low)`, `local_shadow_quality medium (the title's low)`, `water_tessellation_quality medium (the title's low)`. Özellikle `bvh_quality = medium`, RDNA 2’nin 1. nesil Ray Accelerator birimlerini ciddi yavaşlatır (+3–5 ms/kare).
3. **`vodka-rdna`’da `LARP_ALIAS_TILED=1` AMD İçin Sabit Kapalı (`!host.is_amd()`):**
   - `vodka-rdna` `poolheap.rs` dosyasında `!host.is_amd()` engeli yüzünden `AliasPool` 1,555 MB’da kaldı. **Redline v0.1.1** bu engeli `LARP_ALIAS_TILED_AMD=1` ile güvenli biçimde (`own_formats=[26]` R11G11B10 izolasyonuyla) aşarak `AliasPool`’u **474 MB**’a indirmiş.
4. **Redline Testinin 1440p Çıkışta Koşması (`2560x1440`):**
   - Monitörleriniz **1920×1080** olmasına rağmen Redline testi `2560x1440` çıkışta koşmuş; bu da FSR çıkış + XeSS FG optik akış + post-process piksel maliyetini **1.78×** artırmış.
5. **Kullanılmayan Donanımsal RDNA 2 Özellikleri:**
   - `vrs_enabled = on` (RDNA 2 Tier 2 Variable-Rate Shading), `rt_directional_shadows = low`, `rt_local_shadows = low`, `shadow_long_shadows = off`, `shadow_alpha_tinted_shadows = off`, `ssro_sample_count = 1`, `reflection_quality = medium` henüz devreye alınmamıştı.
6. **Windows / Laptop Güç Kısıtı:**
   - `GameDVR_Enabled = 1` arka plan kancası açık ve Windows güç planı `Dengeli` (MSI Delta 15’te RX 6700M watt limiti `MSI Center → Extreme Performance` altında açılır).

---

## 3. Redline v0.1.1 Analizi: RX 6600 (8 GB) vs RX 6700M (10 GB) Uyarlama Matrisi

`xSavunBeyHD/redline v0.1.1` doğrudan **`vodka-rdna v1.5.0-pre.2` üzerine** kurulmuştur: `xefg.rs`, `xeunlock.rs` ve `xepacing.rs` dosyaları **baytına kadar aynıdır** — yani tüm `vodka-rdna` AMD shader optimizasyonları (`shader_opt=16127`), `fsr_version` seçimi ve **XeSS 2x/3x/4x/5x/6x** kilidi Redline içinde **%100 korunur**.

Ancak Redline’ın varsayılanları geliştiricinin **RX 6600 (8 GB / 32 CU)** kartına göre sıkılaştırılmıştır. Bizim **RX 6700M (10 GB / 36 CU)** için neyi **alıp** neyi **10 GB’a göre esneteceğimiz**:

| Özellik / Ayar | Redline Varsayılanı *(RX 6600 — 8 GB / 32 CU)* | Bizim RX 6700M Uyarlamamız *(10 GB / 36 CU)* | Gerekçe |
| :--- | :--- | :--- | :--- |
| **Motor (`redline.exe` v0.1.1)** | `Redline v0.1.1` (`fd551d379827`) | **ALINACAK** *(mevcut `vodka-rdna` yedeklenerek)* | Tüm `vodka-rdna v1.5.0-pre.2` + RDNA 2 motor yamaları + yeni F10/F9 arayüzü tek binarde. |
| **`LARP_ALIAS_TILED_AMD`** | `1` (RDNA 2 varsayılan açık) | **`1` (ALINACAK)** | Kendi RX 6700M logunuzda kanıtlı: `AliasPool 1,555 → 474 MB` (**-1.08 GB VRAM**). |
| **`LARP_RT_STAGE_POST_BUILD` + RT Cap** | `1` + max `4` eşzamanlı RT AS build | **`1` (ALINACAK)** | RDNA 2’de ışın izleme hızlandırma yapısı (BVH/BLAS) takılmalarını azaltır. |
| **`LARP_DESC_READ_YIELD`** | `1` (varsayılan açık) | **`1` (ALINACAK)** | Descriptor reader CPU spin çakışmasını azaltır. |
| **`LARP_PACK_COPIES`, `SMART_TRIM`, `VIEW_RESIDENCY`** | `1` (RDNA 2 otomatik) | **`1` (ALINACAK)** | AMD 64 KiB→256 KiB buffer israfını önler, VRAM temizliğini optimize eder. |
| **`StreamBudget` (`--stream-budget`)** | **`2000 MiB`** *(8 GB için kısıtlı!)* | **`null` / Otomatik (`~3,977 MiB`) — KOPYALANMAYACAK!** | RX 6700M’de 9.4 GB DXGI bütçesi ve `refused=0, level=0` var; 2000 MiB’a düşürmek doku akışını gereksiz kısar. |
| **`LARP_TEX_BLOCK_MB`** | Otomatik **`64 MiB`** *(`10194 MiB < 10 GiB` eşiği yüzünden RX 6700M’de de 64’e düşüyor!)* | **`128 MiB` (10 GB’a Yükseltilecek)** | `redline_cardmem.rs` `SHARE_UNDER = 10240 MiB` yüzünden RX 6700M’i 8 GB gibi 64 MiB bloğa sokuyor; 3.1 GB boş VRAM varken **`128 MiB`** blok daha az sürücü heap tahsisi ve daha az sürüş takılması verir. |
| **`LARP_CARD_HEADROOM_MB`** | 8 GB için `512–768 MiB` önerilir | **`256 MiB` (10 GB’a Uyarlanacak)** | XeSS FG patlamalarında yakın-mip dokuları korur ama 10 GB kartta erken doku düşürmeyi tetiklemez. |
| **`LARP_1080P_UI_PLANE`** | 8 GB’da `0` (64 MiB tasarruf) | **`1` (Varsayılan — Kısma Yok)** | 10 GB VRAM’de 64 MiB için tek UI düzlemine düşmeye gerek yok. |
| **`LARP_F16_ALU`** | **`0`** *(Redline ölçümü: `0` = 30.0 ms, `1` = 32.4 ms)* | **`0` (Kapalı Kalacak)** | Daha hızlı + **0 saniye shader derleme** (aşağıya bakın). |
| **Shader Önbelleği (`shaders.data`)** | Commit `62fd515f` cache anahtarını 1 bayt değiştirdi | **SIFIR YENİDEN DERLEME!** | Bilgisayarınızda [D:\launcher\cache\shaders](file:///D:/launcher/cache/shaders) altında **Redline v0.1.1’in zaten derlediği 25.753 shader’lık (901 MB) önbellek hazır!** Onu izole `D:\Antigravity\VODKA\cache\` içine kopyalayacağız (5.5 dk bekleme yok!). |

---

## 4. Faz-2 Uygulama Planı (Onayınız Sonrası Yapılacaklar)

### Adım 1: `D:\Antigravity\VODKA` Motorunu `Redline v0.1.1`’e Yükselt (Yedekli & Sıfır Derleme)
- Mevcut `vodka-rdna v1.5.0-pre.2` binary’lerini `D:\Antigravity\VODKA\backup-vodka-rdna-1.5.0-pre.2\` klasörüne yedekle.
- Resmi `Redline-v0.1.1-win64.zip` SHA-256 doğrulamasını yap (yerel [D:\launcher\redline\redline.exe](file:///D:/launcher/redline/redline.exe) hash’i v0.1.1 ile eşleşiyorsa doğrudan kopyala, değilse v0.1.1 release’ini indirip doğrula). `vodka.exe` + `vodka-launcher.exe` yerine `redline.exe` + `redline-launcher.exe` (ve Windows High-Performance GPU tercihi kaydı `GpuPreference=2`) yerleştir.
- [D:\launcher\cache\shaders](file:///D:/launcher/cache/shaders) ve `pipelines` önbelleğini (zaten bu RX 6700M için derlenmiş 25.753 shader!) izole `D:\Antigravity\VODKA\cache\` içine kopyala → **ilk açılışta 0 saniye shader bekleme**.
- Mevcut `mods/` (`tr_yama`, `winmm.dll`), `plugins/`, `scripts/`, `fsr/`, `xess/`, `D3D12/`, `data/` (`7952987A`) dosyalarına dokunulmaz.

### Adım 2: Kaliteyi Bozmadan GPU Darboğazını Aç (`settings.ini`)
Net görüntü ayarları (**`1920x1080`**, `texture_detail = full`, `global_illumination_quality = medium`, `mirror_quality = high`, `upscaler_mode = quality`) **korunarak** RDNA 2’yi boğan maliyetler temizlenir:
- `bvh_quality = low`, `local_shadow_quality = low`, `water_tessellation_quality = low` *(Series S yereli — RT & gölge darboğazını açar)*
- `vrs_enabled = on` *(RDNA 2 Tier 2 donanımsal VRS — görüntü kaybı olmadan +2–4 FPS)*
- `rt_directional_shadows = low`, `rt_local_shadows = low`, `shadow_long_shadows = off`, `shadow_alpha_tinted_shadows = off`, `ssro_sample_count = 1`, `reflection_quality = medium`
- `upscaler_sharpener = rcas`, `upscaler_sharpening = 0.2` *(ekstra NIS UAV compute geçişini kapatır)*
- `frame_rate = 60` *(temiz baz pacing tavanı)*

### Adım 3: RX 6700M (10 GB) `customEnv` + XeSS 3x/4x/5x/6x Profil Seti
- `launcher-config.json` `customEnv`:
  - `LARP_ALIAS_TILED_AMD = "1"` (`AliasPool` ~474 MB)
  - `LARP_TEX_BLOCK_MB = "128"` (10 GB VRAM’e özel büyük akış blokları)
  - `LARP_CARD_HEADROOM_MB = "256"` (10 GB VRAM’e özel FG tamponu)
  - `LARP_RT_STAGE_POST_BUILD = "1"`, `LARP_DESC_READ_YIELD = "1"`, `LARP_PACK_COPIES = "1"`, `LARP_F16_ALU = "0"`
  - `streamBudget = null` (auto ~3,977 MiB — RX 6600’ün 2000 MiB kısıtı **uygulanmaz**!)
- **4 Hazır Profil & Kısayol (Çift AI Çakışması Çözüldü):**
  1. **Varsayılan — `RX 6700M - FSR 3.1 Quality + XeSS 3x (Smooth 100–120 FPS)`:** `1920x1080`, `fsr_version=3.1`, `upscaler_mode=quality`, `frame_generation=3x`. Baz FPS ~32–40+ FPS’e çıkınca `XeFG pacing` deadline kaçırmadan **gerçek ~8–10 ms kare aralığı** (yağ gibi akıcılık).
  2. **`RX 6700M - FSR 3.1 Quality + XeSS 4x (130–160 FPS)`:** Yükselen baz FPS üstünde 4x çok daha temiz çalışır (`Play-XeSS-4x.cmd`).
  3. **`RX 6700M - FSR 4.1.2 Quality + XeSS 3x (Max Visual)`:** FSR 4 görüntüsünü istediğinizde 4x yerine 3x ile eşleştirerek 36 CU tıkanmasını önler.
  4. **`RX 6700M - FSR 3.1 Balanced + XeSS 5x/6x (240Hz Max)`:** `Play-XeSS-5x.cmd` ve `Play-XeSS-6x.cmd` için baz FPS’i ~38–45+ bandına çekerek yüksek çarpanlarda (`180–240 FPS`) pacing’i korur.

### Adım 4: Windows Sistem Temizliği
- `HKCU:\System\GameConfigStore\GameDVR_Enabled = 0` (XeSS FG proxy swapchain overhead’ini kaldırır).
- `redline.exe` ve `redline-launcher.exe` için Windows High-Performance GPU (`GpuPreference=2`) kaydı eklenir.
- *(Manuel öneri)* Oyun öncesi **MSI Center → User Scenario → Extreme Performance** açarak RX 6700M tam watt (TGP) gücünü kullanın.

### Adım 5: Uygulama Sonrası A/B Doğrulama Hedefleri
2 dakikalık şehir içi sürüş testi sonunda `launcher.log` üzerinden şu 4 değeri doğrulayacağız:
1. **Gerçek Baz FPS (1080p Quality):** `20.2 FPS` → hedef **`32–40+ FPS`**
2. **`XeFG pacing` `gap` & `clamped`:** `24.43 ms` (`%98.7 clamped`) → hedef **`8–11 ms` (`< %15 clamped`)**
3. **`AliasPool` / Toplam VRAM:** `1,555 MB` (`8,352 MB`) → hedef **`~475 MB` (`~6,300 MB`, `level=0`)**
4. **Doku Akış Blokları:** `placed textures ... top block 128 MiB` + `streamBudget auto` doğrulanır.

---

> Planı onaylarsanız Adım 1–4’ü (tüm yedekleri alarak ve 0 saniye shader derlemeyle) hemen uygulayıp doğrulayacağım.
