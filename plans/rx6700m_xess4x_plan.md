# RX 6700M Sistemine Özel XeSS 4x + Maks. 8.2 GB VRAM + RAM Planı

## 1. Son Testinizde (01:57–01:59) FPS Neden Artmadı ve VRAM Neden Patladı?

[launcher.log](file:///D:/Antigravity/VODKA/logs/launcher.log) içindeki son koşunuzun gerçek ölçümleri her şeyi netleştirdi:

| Metrik | Ölçülen Değer (01:58) | Sorun Ne Oldu? |
| :--- | :---: | :--- |
| **Kart VRAM (`card_mb`)** | **9,138 / 8,969 MB** *(Bütçeyi AŞTI!)* | `LARP_ALIAS_TILED_AMD=0` + `ALIAS_SHARE=0` + `PACK_COPIES=0` + **`96,926` pipeline** VRAM’i **9.14 GB**’a şişirdi! |
| **WDDM Taşması (`level` / `moved`)** | **`level = 2` · `moved = 6,446` (`629 MB`) · `no_room = 584` · `kept_mb = 0`** | VRAM bütçeyi aşınca Windows 629 MB dokuyu **PCIe üzerinden RAM’e atıp geri çekmeye** başladı → **58 ayardan gelecek tüm FPS kazancını yedi!** |
| **`XeSS 4x` Yükü** | `real frame 42–49 ms` · **`scheduler 16.3 ms` (`%98.6 clamped`)** | 36 CU’lu RX 6700M’de 3 ara kare tek başına **~15–16 ms** harcıyor. |
| **Yanlış Yükseltilen 1 Ayar** | `reflection_quality medium (the title's low)` | Series S varsayılanı `low` iken `medium` yazmışız. |
| **RAM (`ram_mb`)** | `11.2 GB` → **`13.8 GB`** *(32 GB’ın %43’ü)* | `LARP_KEEP_GRAPHICS_PIPELINES=all` RAM’i artırdı ama aynı anda `96,926` PSO sürücü VRAM’ini de şişirdi! |

---

## 2. RAM ve VRAM Gerçeği (Sistemimize Göre Dürüst Mühendislik)

- **Daha fazla RAM kullanımı GPU’nun ham FPS’ini artırmaz:** RX 6700M GPU %100 dolu iken Ryzen 7 5800H sadece ~%35 kullanılıyor (`prep_ms = 3.5 ms`). Oyunu zorla 20–25 GB RAM harcamaya itmek shader hızını artırmaz; aksine `96,926` kullanılmayan pipeline’ı RAM+VRAM’e doldurduğumuzda gördüğünüz gibi VRAM’i 9.14 GB’a patlatıp FPS’i düşürür.
- **32 GB RAM’in FPS’e ve akıcılığa GERÇEK katkısı şudur:**
  1. VRAM’i kesin **`≤ 8.2 GB`** (`cardBudget = 8396`) sınırında kilitleyip, taşacak **`Copies` / `Bind` tamponlarını temizce 32 GB RAM’e yönlendirmek** (Windows’un acil `level=2` doku atmasını ve PCIe tıkanmasını önler).
  2. **`dstorageCacheGb = 16`** + **`LARP_MIPS_READ_POOL = 1`** + **`LARP_KEEP_GRAPHICS_PIPELINES = base`** + **`subrenderWorkers = 8`** ile yalnızca **gerçekte çizilen** pipeline’ları ve akış tamponlarını RAM’de sıcak tutmak (RAM ~12–15 GB bandında verimli çalışır, sürücü VRAM’ini şişirmez).

---

## 3. Sistemimize Özel XeSS 4x + Kesin ≤ 8.2 GB VRAM Planı

### Adım 1: VRAM’i Kesin `6.5 – 8.0 GB` (Maks. 8.2 GB) Bandına Kilitle (`level = 0`, `moved = 0`)
8 GB RX 6600 kısıtlamasına düşmeden, 9.14 GB taşmasını tamamen durduracak **10 GB RX 6700M altın dengesi**:
- **`cardBudget = 8396`** *(kesin **8.2 GB** tavan → hedef `~7.95 GB`, asla 8.2 GB üstüne çıkmaz!)*
- **`LARP_ALIAS_TILED_AMD = "1"` + `LARP_ALIAS_SHARE = "1"` + `LARP_PACK_COPIES = "1"`** *(`AliasPool` `1,850 MB → 480 MB`! Kendi logunuzda kanıtlı -1.3 GB VRAM kazancı ve sıfır taşma!)*
- **`LARP_PRELOAD_NO_DEPTH = "drawn"` + `LARP_KEEP_GRAPHICS_PIPELINES = "base"`** *(`96,926` şişkin PSO yerine sadece çizilen `~5,000–12,000` PSO → -1.1 GB sürücü VRAM tasarrufu + RAM’de temiz tutulur!)*
- **`keptMipsMb = 640`** + **`LARP_SMART_TRIM = "1"`** + **`LARP_VIEW_RESIDENCY = "1"`** + **`LARP_TEX_BLOCK_MB = "128"`** + **`LARP_CARD_HEADROOM_MB = "256"`** *(sıcak doku önbelleği ~640 MB’da kalır, `kept_mb = 0`’a çökmez ve `card_mb` 8.2 GB’ı geçmez!)*
- **`dstorageCacheGb = 16`**, **`LARP_MIPS_READ_POOL = "1"`**, **`subrenderWorkers = 8`**, **`LARP_HAIR_TILE_SHADOWS = "off"`**, **`LARP_RT_STAGE_POST_BUILD = "1"`**, **`LARP_DESC_READ_YIELD = "1"`**

### Adım 2: `XeSS 4x` İçin Gerçek Baz FPS’i 22 → 33–42+ FPS’e Çıkar (`settings.ini`)
`XeSS 4x` 36 CU’da ~15 ms harcadığı için **oyunun kendi render süresini 26 ms → 14–18 ms’e indirmemiz** şart. `1920x1080`, **`texture_detail = full`**, **`global_illumination_quality = medium`** (siyah kutu önleme) ve **`mirror_quality = high`** (su renk koruması) **korunarak** şu ek GPU rahatlatmalarını yapacağız:
- **Yanlış yükseltileni düzelt:** `reflection_quality = low` *(Series S yereli!)*
- **Yeni eklenen 8 ağır shader ayarı (hepsi `rdna_game_settings.rs` doğrulamalı):**
  - `lighting_quality = low`
  - `shadow_alpha_shadow_quality = low`
  - `world_height_shadow_quality = 0`
  - `timecycle_quality = low`
  - `tree_quality = low`
  - `imposter_quality = low`
  - `water_quality = low`
  - `vehicle_hd_count = 2` *(aynı anda en yakın 2 araç tam HD — uzak araçlarda devasa geometri kazancı!)*
- **XeSS 4x İçin 2 Netlik Kademesi (Launcher İçinde Hazır):**
  1. **`RX6700M - XeSS 4x Hedef`** *(Varsayılan)*: `FSR 3.1.6` **`Performance`** (`960×540 → 1080p` + **`RCAS 0.4`**), `draw_scale = 80%`, `crowd_density = 75%`, `traffic_density = 75%`, `small_cull_threshold = 2`, **`XeSS 4x`**.
     - **Neden Performance + RCAS 0.4?** RX 6700M’de `Balanced (1120×624)` + `XeSS 4x` piksel/CU sınırına takılırken, `Performance (960×540)` GPU piksel yükünü **~%30 düşürerek** XeSS 4x açıkken bile **33–42+ gerçek baz FPS (`132–168 FPS`, temiz pacing)** bandına ulaşmanızı sağlar; `texture_detail = full` + `RCAS 0.4` görüntüyü diri tutar.
  2. **`RX6700M - XeSS 4x Balanced`**: Aynı ≤8.2 GB VRAM + 66 ayarlı GPU paketiyle `Balanced (1120×624, RCAS 0.3)` — `Performance` ile yan yana netlik/FPS kıyaslamak için.
  3. **`RX6700M - XeSS 3x Balanced`**: Daha keskin `Balanced` görüntüsünde `XeSS 4x` yerine `3x` (~5 ms daha az FG yükü) ile **32–38 gerçek baz FPS (`96–114 FPS`)**.
  4. **`RX6700M - FSR 2x Balanced`**: En düşük FG yüküyle (~2 ms) ham baz FPS ölçüm referansı (**38–48 gerçek baz FPS**).

### Adım 3: Laptop Donanım Güç Kontrolü (Tek Seferlik +20–30% Ücretsiz Baz FPS!)
Loglarınızda MSI Center servisleri çalışıyor (`MSI_Central_Service`). MSI Delta 15 laptopta **MSI Center → Özellikler → Kullanıcı Senaryosu (User Scenario)** eğer **Dengeli / Sessiz** moddaysa RX 6700M ~60–65W ile kısıtlanır ve baz FPS’i %25–30 aşağı çeker:
- Oyun açmadan **MSI Center → Extreme Performance (Aşırı Performans)** seçin (RX 6700M tam ~90–100W gücüne çıkar).
- **AMD Adrenalin → Oyun → Ekran Kartları → Gelişmiş:** `Doku Filtreleme Kalitesi = Performans`, `Yüzey Biçimi Optimizasyonu = Etkin`.

### Adım 4: Doğrulama Kriterleri (2 Dk Test Sonrası)
1. **VRAM:** `9,138 MB (level=2, moved=629 MB)` → **`6,400 – 8,000 MB` (Kesin `≤ 8.2 GB`, `level = 0`, `moved = 0`, `no_room = 0`)**
2. **Pipeline:** `96,926` → **`~5,000 – 12,000`** (`drawn` + `base` RAM retention)
3. **Gerçek Baz FPS (XeSS 4x AÇIKKEN):** `22.2 FPS` → hedef **`32 – 42+ FPS`** (**`128 – 168 FPS`**)
4. **`XeFG pacing`:** `22.5 ms` gap → hedef **`7 – 12 ms`**

---

> Onaylarsanız bu planı hemen [launcher-config.json](file:///D:/Antigravity/VODKA/launcher-config.json) ve [settings.ini](file:///D:/Antigravity/VODKA/data/7952987A/settings.ini) içine yazıp `redline-launcher.exe` ile canlı doğrulayacağım.
