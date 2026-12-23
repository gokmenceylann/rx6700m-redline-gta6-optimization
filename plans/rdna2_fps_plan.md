# Faz-3 Performans Analizi ve RDNA 2 FPS Artış Planı (Kaliteyi Bozmadan)

## 1. Son Playtest Sonuçlarınız ([launcher.log](file:///D:/Antigravity/VODKA/logs/launcher.log), 00:38–00:57)

Önceki `vodka-rdna` oturumuna göre **`Redline v0.1.1`** geçişi tek başına ciddi bir sıçrama yaptı:

| Metrik | Önceki (`vodka-rdna`) | Yeni (`Redline v0.1.1`) | Değişim |
| :--- | :---: | :---: | :---: |
| **Gerçek Baz FPS (dünya içi)** | 20.2 medyan *(max 22.9)* | **25.5 medyan** *(P90 29.2, max 30.9)* | **+%26 baz FPS** |
| **Hitch (>65 ms takılma)** | 101 | **15** | **-%85 takılma!** |
| **`AliasPool` VRAM** | 1,555 MB | **481 MB** | **-1,074 MB VRAM** |
| **Toplam Kart VRAM (`card_mb`)** | 8,352 / 8,933 MB | **6,263 / 9,426 MB** *(`level=0, refused=0`)* | **-2.09 GB VRAM rahatlaması** |
| **XeSS 6x Pacing (`gap`)** | 4x’te `24.43 ms` | **6x’te `9.79 ms` ort.** *(min 6.38 ms)* | **2.5× daha akıcı kare aralığı!** |

---

## 2. Kritik Bulgu: Faz-2 Grafik Ayarlarımızın Hiçbiri Bu Testte Çalışmamış!

Log satırları (`5116`, `5152`) ve güncel [settings.ini](file:///D:/Antigravity/VODKA/data/7952987A/settings.ini) incelendiğinde **çok büyük bir tespit** ortaya çıktı:

```text
settings D:\Antigravity\VODKA\data\7952987A\settings.ini: 8 of 138 options set:
frame_rate=60, upscaler=fsr, upscaler_mode=balanced, frame_generation=4x,
frame_generator=xess, reflex=off, anti_lag=off, first_person=off
```

- **Ne oldu?** Redline Launcher içinden bir ayar/preset değiştirildiğinde Launcher `settings.ini`’yi kendi UI alanlarıyla yeniden yazmış ve `[untested]` altındaki **tüm 23 GPU optimizasyonumuzu silmiş**!
- Yani son testte oyun **hiçbir grafik optimizasyonu olmadan, ham Series S stok ayarlarıyla** çalışmış:
  - `volumetrics_quality = 4` (**ULTRA sis/hacimsel ışık!**) — biz `low` planlamıştık
  - `shadow_soft_shadows = high` — biz `low` planlamıştık
  - `directional_shadow_quality = medium` — biz `low` planlamıştık
  - `rt_dynamic_shadows = on` + `shadow_particle_shadows = on` — biz `off` planlamıştık
  - `ssro_sample_count = 2` — biz `1` planlamıştık
  - `vrs_enabled = off` — RDNA 2 donanımsal Tier 2 VRS **hiç açılmamış!**
  - `draw_scale = 100%` — biz `90%` planlamıştık

---

## 3. Topluluk RDNA 2 Araştırması (Aralık 2026 GitHub Bulguları)

İnternetteki aktif RDNA 2 VODKA geliştiricileri ve fork’ları incelendi:

1. **`Momenzi/Vodka_AMD v0.8.1-amd.5` (RX 6600 XT 8 GB / 32 CU — sizin RX 6700M 36 CU’dan %12 daha zayıf kart!):**
   - **Ölçülen gerçek FPS (Frame Gen KAPALI, 1080p FSR 3.1.6 Quality):** Yoğun güneşli şehir merkezinde **`32–35 FPS`**, akşam/gece **`37–45 FPS`**!
   - **Kullandığı kilit ayarlar:** `bvh_quality=low`, `rt_local_shadows=low`, `rt_lod_light_shadows=off`, **`LARP_PRELOAD_NO_DEPTH=drawn`** *(başlangıç pipeline sayısını ~%60 azaltır, -300–400 MB VRAM)*, artı WDDM residency önceliklendirmesi.
2. **`xSavunBeyHD/redline v0.1.1` (mevcut motorumuz) içindeki kullanılmamış 2 RDNA 2 bayrağı:**
   - **`LARP_PRELOAD_NO_DEPTH=drawn`**: Mevcut testinizde `pipelines=89,075` yüklüydü; `drawn` modu sadece çizilen pipeline’ları önden yükler (görüntü kaybı **0**, bellek & sürücü yükü daha hafif).
   - **`LARP_HAIR_TILE_SHADOWS=off`**: `apps/larp/src/hair.rs` içinde doğrulandı — `rt_local_shadows=low` iken bile zorla açılan saç RT gölge yamasını kapatır (kalabalık sahnelerde ekstra RDNA 2 RT kazancı, neredeyse fark edilmez).
3. **`NeoScraids/XeFG-XMX v0.3.0` (21 Aralık 2026 — deneysel `.asi` mod):**
   - Intel’in XMX multi-frame modelini normal shader’lara portlayıp `2x–6x` yapıyor. Ancak şimdilik sadece RX 9070 XT’de 8 dk test edilmiş ve çökme riski taşıyor; bizdeki yerleşik `Redline` `xeunlock + xepacing` zaten `6x`’te `9.79 ms` gap ile çok daha kararlı çalışıyor (şimdilik **kurmuyoruz**, sadece not ediyoruz).
4. **`skuza-oss/vodka v0.9.0-rc.4` (21 Aralık 2026):**
   - Yeni **Smooth Frame Pacing (`#2566`)** +%20–25 `1% low` artışı getiriyor ama henüz `vodka-rdna`’nın AMD shader optimizasyonlarını (`shader_opt=16127`) ve 6x XeSS’i içermiyor. `vodka-rdna` / `Redline` v0.9.0’a geçtiğinde anında bir üst sıçrama daha alacağız.
5. **Bilgisayarınızda Tespit Edilen 4 Sistem/Sürücü Darboğazı (Kayıt Defterinden Okundu):**
   - **Windows Güç Planı:** Hâlâ **`Dengeli`** (`381b4222-...`) — Yüksek Performans yok/aktif değil.
   - **AMD Laptop `EnableUlps = 1`:** Çift GPU’lu Ryzen 5800H + RX 6700M laptoplarda ULPS (Ultra Low Power State) dGPU frekans düşüşüne ve `gpu_wait_ms = 87 ms` gibi ani takılmalara yol açar.
   - **AMD Adrenalin `Surface Format Optimization = OFF` (`SurfaceFormatReplacements = 0`):** Açılması RDNA 2’de görüntü kaybı olmadan bellek bant genişliği kazandırır.
   - **AMD Adrenalin `Texture Filtering Quality = Standard` (`TFQ = 1`):** `Performance` ayarı RDNA 2 doku doldurma hızında ücretsiz **+%2–4 FPS** verir.

---

## 4. Faz-3 Optimizasyon Planı (Görüntü Kalitesini Bozmadan +8–15 Gerçek Baz FPS)

Net görüntü unsurlarına (**`1920x1080`**, `texture_detail = full`, `global_illumination_quality = medium`, `mirror_quality = high`, `upscaler_mode = quality` veya `balanced`) **dokunmadan** şu 4 katmanı uygulayacağız:

### Adım 1: `[untested]` GPU Ayarlarını Geri Yükle + Launcher Silme Koruması
- [settings.ini](file:///D:/Antigravity/VODKA/data/7952987A/settings.ini) içine tüm RDNA 2 ayarlarını geri yazacağız:
  - `volumetrics_quality = low`, `volumetrics_lighting_quality = low`, `volumetrics_raymarch_resolution_unclamped = off` *(Series S `4 = Ultra` sis maliyetini kaldırır — tek başına **+3–5 FPS**!)*
  - `vrs_enabled = on` *(RDNA 2 Tier 2 donanımsal VRS — kalite kaybı olmadan **+2–4 FPS**)*
  - `bvh_quality = low`, `rt_directional_shadows = low`, `rt_local_shadows = low`, `rt_dynamic_shadows = off`, `rt_lod_light_shadows = off` *(RDNA 2 RT birimlerini rahatlatır — **+3–4 FPS**)*
  - `directional_shadow_quality = low`, `local_shadow_quality = low`, `shadow_soft_shadows = low`, `shadow_grass_shadows = low`, `shadow_long_shadows = off`, `shadow_alpha_tinted_shadows = off`, `shadow_particle_shadows = off`
  - `ssro_sample_count = 1`, `reflection_quality = medium`, `water_tessellation_quality = low`, `draw_scale = 90%`, `crowd_density = 85%`, `traffic_density = 85%`
  - `upscaler = fsr`, `fsr_version = 3.1`, `upscaler_mode = quality`, `upscaler_sharpener = rcas`, `upscaler_sharpening = 0.25`
- **Silinmeyi Önleme:** [launcher-config.json](file:///D:/Antigravity/VODKA/launcher-config.json) içinde `graphicsOverride: false` + `graphicsPreset: ""` yapacağız ve [launch-rx6700m.ps1](file:///D:/Antigravity/VODKA/scripts/launch-rx6700m.ps1) içine bir **ayar koruma kontrolü** ekleyeceğiz (Launcher’da yanlışlıkla preset’e tıklansa bile `[untested]` optimizasyonları uçmayacak).

### Adım 2: Topluluk Kanıtlı Yeni `Redline` RDNA 2 Runtime Bayrakları (`customEnv`)
Mevcut RX 6700M 10 GB `customEnv` setine şu 2 kanıtlı bayrağı ekleyeceğiz (**0 saniye shader yeniden derleme**):
- `LARP_PRELOAD_NO_DEPTH = "drawn"` *(başlangıç pipeline sayısını `89,075` → sadece çizilenlere indirir, -300–400 MB VRAM)*
- `LARP_HAIR_TILE_SHADOWS = "off"` *(saç RT gölge yamasının RDNA 2 RT yükünü kaldırır)*

### Adım 3: Laptop & AMD Sürücü Optimizasyonları (Sıfır Kalite Kaybı)
- **Windows Güç Planı:** `Yüksek Performans` (High Performance) güç planını oluşturup/etkinleştirip CPU/PCIe güç tasarrufu gecikmelerini kaldıracağız (işlem geri alınabilir).
- **AMD Adrenalin (kullanıcı tarafı 2 tık — veya izin verirseniz güvenli kılavuzla):**
  - *Adrenalin → Oyun → Ekran Kartları → Gelişmiş:*
    - **Doku Filtreleme Kalitesi:** `Performans`
    - **Yüzey Biçimi Optimizasyonu:** `Etkin`
    - **AMD Smart Access Memory (SAM):** Adrenalin → *Performans → Ayarlanıyor* kısmında aktif mi kontrol edin (kapalıysa BIOS’tan açmak RDNA 2’de **+%5–12 FPS** kazandırır).
  - **MSI Center → User Scenario → Extreme Performance** (RX 6700M tam watt TGP kilidini açar).
- *(Opsiyonel — onayınıza bağlı):* **`EnableUlps = 0`** (yönetici izni + yeniden başlatma gerektirir; dGPU uyku kaynaklı `87 ms` hitch’leri bitirir).

### Adım 4: XeSS Çarpan Stratejisi (34–42+ Baz FPS Üzerinde)
Son logunuz çok değerli bir şey kanıtladı: **`6x`’te `gap = 9.79 ms`** (`~102–154 FPS`) çok temiz çalışırken, baz FPS `34–42+` bandına çıktığında:
- **En net + yüksek FPS:** `FSR 3.1.6 Quality` (`1280×720 → 1080p`, `rcas 0.25`) + **`XeSS 4x`** → **135–165 FPS** (240 Hz / 144 Hz monitörde keskin görüntü!)
- **Maksimum 240 Hz akıcılık:** `FSR 3.1.6 Quality` + **`XeSS 6x`** → **180–230+ FPS** (`~4.5–6.5 ms` kare aralığı!)
- **En keskin FSR 4 seçeneği:** `FSR 4.1.2 Quality` + **`XeSS 4x`** (`Play-FSR4-XeSS-4x.cmd` ekleyeceğiz; baz FPS ~29–34’e çıkınca FSR 4 bile 4x’te çok akıcı olacak!).

### Adım 5: A/B Doğrulama Hedefleri
Uygulama sonrası 2 dakikalık şehir içi testte `launcher.log` üzerinden şu değerleri doğrulayacağız:
1. **`settings.ini` doğrulaması:** `8 of 138` değil → **`37 of 138 options set`** (`vrs_enabled=on`, `volumetrics_quality=low`, `bvh_quality=low`, `rt_dynamic_shadows=off` aktif!).
2. **Gerçek Baz FPS (1080p Quality):** `25.5 FPS` → hedef **`34–42+ FPS`** (`Momenzi` RX 6600 XT 32–35 FPS üstünde!).
3. **Başlangıç Pipeline / VRAM:** `89,075` → azaltılmış `drawn` preload, `AliasPool ~480 MB`, `level=0`.
4. **Hitch (>65 ms):** `15` → hedef **`< 5`**.

---

> Onaylarsanız Adım 1, 2, 3 (Windows Yüksek Performans planı) ve 4’ü hemen uygulayacağım (`EnableUlps = 0` için yönetici izni isteyip istemediğinizi de belirtirseniz ona göre dahil ederim).
