# RX 6700M 10 GB — Redline (`v0.3.1`) GTA VI Optimizasyon Paketi (`v1.1.0`)

**AMD Radeon RX 6700M (10 GB VRAM, RDNA 2, 36 CU)** + **AMD Ryzen 7 5800H (8C/16T)** + **32 GB RAM** (MSI Delta 15) için **1080p HLX FSR 4.1.2 Quality + Intel XeSS 4x Frame Generation** odaklı, log ve canlı testlerle doğrulanmış tam konfigürasyon ve optimizasyon rehberi.

> **Yasal Uyarı:** Bu repo ve sürümleri **hiçbir oyun dosyası, kayıt (save), DLL, `.dxil` shader paketi veya log içermez**. Yalnızca metin tabanlı yapılandırma dosyalarını (`launcher-config.json`, `settings.ini`, `hlx_fsr4.ini`) ve optimizasyon notlarını barındırır.

---

## Donanım ve Hedef Profil

| Bileşen | Değer |
| :--- | :--- |
| **GPU** | AMD Radeon RX 6700M 10 GB (`10,194 MiB` fiziksel VRAM, RDNA 2 / Navi 22, 36 CU) |
| **Windows DXGI VRAM Bütçesi** | `9,426 MB` boşta / `9,051 MB` yük altında (DWM ile) |
| **CPU** | AMD Ryzen 7 5800H (8 çekirdek / 16 izlek, Zen 3) |
| **RAM** | 32 GB DDR4 |
| **Çözünürlük & Upscaler** | `1920×1080` · **HLX FSR 4.1.2 Full (RDNA 2 INT8)** · **Quality** (`1280×720 → 1920×1080`) |
| **Frame Generation** | **Intel XeSS FG** (`2x / 3x / 4x / 6x` profilleri, aktif: `4x`) |
| **Runtime** | `Redline v0.3.1` (`redline-launcher.exe`, `series-s` bellek profili) |

---

## `v1.1.0` Yenilikleri ve Ölçülen Sonuçlar

| Metrik | Önceki Durum (Vice City, 8 GB Sınır) | **`v1.1.0` (RX 6700M 10 GB Optimize)** |
| :--- | :---: | :---: |
| **VRAM Kullanımı & Baskı** | `8,295 / 8,192 MB` (`L=4`, `1,431 MB` PCIe taşması, `no_room=2,822`) | **`7,011 – 8,181 / 8,704 MB`** (**`L=0`**, **`0 MB` taşma**, **`no_room=0`**) |
| **`RayTracing` Havuzu** | `1,637 MB` (`rt_free_mb = 627 MB` israf) | **`260 – 657 MB`** (`rt_free_mb = 60–100 MB`) |
| **Korunan Mip'ler (`kept_mb`)** | `0 MB` (dokular siliniyordu) | **`962 – 1,023 MB`** (doku netliği korunuyor) |
| **Vice City Dışı Gerçek FPS (FG Kapalı)** | `24–27 FPS` | **`27.6 – 30.7 gerçek FPS`** (`0 over 50 ms`) |
| **Vice City Gerçek FPS (FG Kapalı / 2x)** | `9–14 FPS` | **`21.2 – 28.7 gerçek FPS`** (`0 over 100 ms`) |
| **Vice City Gerçek FPS (`XeSS 4x`)** | `11–14 FPS` (`46–56 FG FPS`, ağırlaşma) | **`19 – 23 gerçek FPS`** (**`74 – 83 FG FPS`**, `0 over 100 ms`) |

---

## Yapılan Tüm Optimizasyonlar (Eksiksiz Liste)

### 1. RX 6700M 10 GB Özel VRAM & Bellek Yönetimi (`launcher-config.json`)
- **`cardBudget = 8704` (8.5 GB) + `LARP_CARD_HEADROOM_MB = 320` → `target_mb = 8,384 MB`:**
  Windows DXGI bütçesi yük altında `9,051 MB`'a indiğinde WDDM'in PCIe RAM'e taşmasını engellemek için ~`667 MB` güvenli tampon bırakır; eski `8192 MB` sınırına göre `+576 MB` daha fazla gerçek VRAM açar.
- **`streamBudget = 4096` + `keptMipsMb = 1024` + `LARP_TEX_BLOCK_MB = 64`:**
  `1080p FSR Quality` + `full`/`high` dokular için rahat akış alanı sağlar; kamera dönüşlerinde dokuların silinip yeniden yüklenmesini önler.
- **`LARP_CARD_HEAP_MB = 32` + `LARP_RT_CARD_HEAP_MB = 8`:**
  Redline `8.5–12 GiB` sınıfı için ideal yığın boyutları; RT yığınlarında boşa giden `400–627 MB` iç parçalanmayı (`rt_free_mb`) geri kazandırır.
- **`LARP_RT_COMPACT_PREBUILT = 1`:**
  Redline RDNA 2 BLAS sıkıştırması (`fd93a58` güvenli bellek emekliliği ile); `RayTracing` VRAM kullanımını **%35–55** azaltır.
- **`LARP_TIGHT_BUDGET = 0`:**
  RX 6700M'in (`10,194 MiB`) yanlışlıkla `< 8.5 GiB` sıkı-bütçe moduna düşmesini engeller.
- **`LARP_ALIAS_SHARE = 1`, `LARP_ALIAS_TILED_AMD = 1`, `LARP_PACK_COPIES = 1`, `LARP_SMART_TRIM = 1`, `LARP_VIEW_RESIDENCY = 0`:**
  RDNA 2 için tiled alias havuzu (~950 MB VRAM tasarrufu) ve akıllı boş yığın temizliği.
- **`diagnosticMode = false`:**
  `LARP_D3D12_DRED=1` ve her kare `debug` loglamasının yarattığı FPS ve bellek kaybını kaldırır.

### 2. Görüntü Kalitesi, HLX FSR 4.1.2 & Intel XeSS FG
- **`HLX FSR 4.1.2 Full` (RDNA 2 INT8 çekirdekli):** `fsr/hlx_fsr4.ini` (`DeepReuse = exact`) ile RDNA 2 özel INT8 çekirdeklerini (`i8_p6.dxil`, `~2.15 ms` @ 1080p Quality) çalıştırır.
- **Upscaler & Keskinleştirme:** `upscaler = fsr`, `fsr_version = 4`, `upscaler_mode = quality`, `upscaler_sharpener = rcas`, `upscaler_sharpening = 0.3`.
- **Intel XeSS FG:** `frame_generator = xess`, `frame_generation = 4x` (`LARP_XESS_MFG_UNLOCK = 1`, `LARP_XESS_FG_PACING = 1`, `LARP_FRAME_PACING = 0`, `LARP_FG_PAUSE_SPEED = 0`). Launcher içinde `2x / 3x / 4x / 6x` profilleri hazır.
- **Yüksek Doku Netliği:** `texture_detail = full`, `texture_streaming_quality = high`, `ped/ped_prop/vehicle/weapon_max_texture_quality = high`, `LARP_ANISOTROPY = 16`, `LARP_TEXTURE_BIAS = 0`.

### 3. RDNA 2 Kararlılık & İlk Açılış Shader Kilitleri
- **`LARP_RT_HOLD_FRAMES = 0`**, **`LARP_F16_ALU = 0`**, **`LARP_SHADOW_REPLACE_FILTER = 0`**, **`LARP_AMD_GLASS_PREPASS = 0`**, **`LARP_RT_STAGE_POST_BUILD = 1`** — İlk açılışta beyaz/bozuk shader, 16×16 yatay gölge çizgisi ve cam shader çökmesini engeller.
- **`global_illumination_quality = medium`** — RDNA 2'de gölgeli alanlardaki siyah kutuları önler.
- **`mirror_quality = high`** — Su ve yansıma renk doğruluğunu korur.

### 4. Vice City FPS & Akıcılık Optimizasyonu
- **Motor / CPU / Kare Teslimi Hızlandırmaları (`launcher-config.json`):**
  - **`LARP_SUBMIT_AHEAD = "1"`:** Redline `v0.3.1` asenkron komut gönderimi ve `150 µs` adaptif spin-linger (`prep_ms` sıçramalarını `43 ms → 4–8 ms` bandına indirir).
  - **`subrenderWorkers = 5` + otomatik `LARP_THIN_THREADS` + `LARP_THIN_BOOST = "highest"` + `LARP_DESC_READ_YIELD = "1"`:** Ryzen 7 5800H (8C/16T) üzerinde çekirdek aşırı dolmasını ve `39 ms` çevirmen beklemelerini önler.
- **Vice City GPU / Draw-Call Dengesi (`settings.ini`):**
  - `draw_scale = 60%`, `lod_scale = 0.6`, `crowd_density = 50%`, `traffic_density = 50%`, `grass_lod = 0.5`, `vehicle_hd_count = 1`, `small_cull_threshold = 3`, `max_tex_upgrades_per_frame = 10`, `vrs_enabled = on`.
  - Şehir içi ağır pixel shader'lar (`lighting`, `directional_shadow`, `shadow_soft_shadows`, `pom`, `subsurface_scatter`, `alpha_transmission`, `fur`, `hair`, `particle`, `timecycle`, `decal`, `water`, `water_lighting`, `deepsurface`) `low`, `water_reflection = 512×256` (dokular `full/high`, `GI = medium` ve `mirror = high` korunarak).
  - *(İsteğe bağlı +4–6 gerçek FPS ipucu: Vice City'nin en yoğun bölgelerinde de sabit `27–30+` gerçek FPS için F10 menüsünden `upscaler_mode = balanced` + `upscaler_sharpener = redline` seçilebilir.)*

### 5. Test Edilip Bilinçli Olarak Kapatılan Ayarlar
- `LARP_1080P_UI_PLANE = 0` → 1080p ekranda harita/HUD'ı 2× büyüttüğü için kaldırıldı.
- `LARP_THIN_PRIORITY = above` → Oyunun ana simülasyon/kontrol iş parçacığını boğup ağırlaşma yaptığı için kaldırıldı (varsayılan `demand` + `LARP_THIN_BOOST = highest` kullanılıyor).
- `LARP_RT_FAST_TRACE = all` → Statik BLAS inşasında sürüş içi `105–162 ms` takılmalara yol açtığı için kaldırıldı (varsayılan `TlasOnly` daha akıcı).
- `LARP_THIN_THREADS = 8` + `subrenderWorkers = 8` → Ryzen 7 5800H'de çekirdek çakışması ve `39 ms` `thin_wait_ms` sıçraması yaptığı için `subrenderWorkers = 5` + otomatik `LARP_THIN_THREADS` ayarına geçildi.
- `LARP_F16_ALU = 1` → 22 dakikalık shader derlemesi ve RDNA 2'de ilk açılış beyaz shader hatası nedeniyle kapalı (`0`) tutuluyor.

---

## Kurulum

1. **Release ZIP** dosyasını (`rx6700m-redline-configs-v1.1.0.zip`) indirin.
2. `launcher-config.json` dosyasını şu klasöre kopyalayın *(önce mevcut dosyanızı yedekleyin ve `paths` bölümündeki kendi oyun/Redline klasör yollarınızı düzenleyin)*:
   ```text
   %APPDATA%\app.porthub.redline\launcher-config.json
   ```
3. `settings.ini` dosyasını Redline veri klasörünüze kopyalayın (ör. `D:\launcher\7952987A\7952987A\settings.ini`).
4. İsteğe bağlı olarak `HLX FSR 4.1.2` kullanıyorsanız `hlx_fsr4.ini` dosyasını `<redline>\fsr\hlx_fsr4.ini` içine yerleştirin.
5. Oyunu doğrudan **`redline-launcher.exe`** üzerinden başlatın. *(Not: Oyun içinden FG'yi `off` yaparsanız, tekrar XeSS FG açmak için oyunu yeniden başlatmanız gerekir.)*

---

## Değişiklik Geçmişi

- **`v1.1.0` (2026-12-25):** Redline `v0.3.1` uyumu, RX 6700M 10 GB (`8704 MB` / `8384 MB` hedef) VRAM optimizasyonu, `L=0` / `0 MB` taşma, `LARP_RT_COMPACT_PREBUILT=1`, `LARP_SUBMIT_AHEAD=1`, `subrenderWorkers=5`, `LARP_THIN_BOOST=highest` + `LARP_DESC_READ_YIELD=1`, Vice City GPU/draw-call dengesi ve `diagnosticMode=false`.
- **`v1.0.0` (2026-12-23):** İlk RX 6700M Redline konfigürasyonu, `HLX FSR 4.1.2` + `XeSS 2x/3x/4x/6x` profilleri ve ilk açılış beyaz shader düzeltmeleri.
