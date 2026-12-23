# VODKA RX 6700M + XeSS Multi-Frame Generation (3x–6x) Optimizasyon Planı

## 1. Kod ve Playtest Log Analizi (Neden Mevcut Kurulum Yetersiz?)

`skuza-oss/vodka` (mevcut `v0.8.1`), `VGLALALA/vodka-rdna` (`v1.5.0-pre.2`), `xSavunBeyHD/redline` kaynak kodları ve son playtest logunuz (`D:\Antigravity\VODKA\logs\launcher.log`) incelendiğinde 4 net darboğaz tespit edildi:

1. **Upstream VODKA v0.8.1’de XeSS FG 2x ile Kilitli:**
   - Intel’in `libxess_fg.dll` kütüphanesi Intel Arc dışındaki (AMD/NVIDIA) kartları **2x** ile sınırlar.
   - Upstream `vodka.exe` v0.8.1’deki `xefg.rs`, bu kilidi kaldıran bellek yamasını (`xeunlock.rs`) ve çoklu kare zamanlayıcısını (`xepacing.rs`) **içermez**.
   - Buna karşılık `VGLALALA/vodka-rdna v1.5.0-pre.2` kaynak kodundaki `xeunlock.rs` + `xepacing.rs`, **`libxess_fg.dll 1.3.1.78`** için 5 doğrulamalı yama (`U1..U5`) ile kilidi **6x’e kadar (2x / 3x / 4x / 5x / 6x)** açar ve her üretilen kareye kendi zaman dilimini (`slot_target`) atayarak kare yığılmasını (clumping) engeller.
   - **Sisteminizdeki `D:\Antigravity\VODKA\xess\libxess_fg.dll` doğrulandı:**
     - `TimeDateStamp = 0x69cb0f4d` *(birebir eşleşme)*
     - `SizeOfImage   = 0x015ed000` *(birebir eşleşme)*
     - Yani mevcut XeSS DLL’iniz **%100 unlock + pacing uyumlu**.

2. **Upstream VODKA v0.8.1’de AMD Shader Hızlandırmaları Eksik (~%30 Baz FPS Kaybı):**
   - `vodka-rdna v1.5.0-pre.2`, upstream VODKA 0.8.1’in GPU shader geçişlerini koruyup üstüne AMD RDNA 2’ye özel şu optimizasyonları ekler:
     - `LARP_LOOP_FOLD`, `LARP_LOOP_TAILS`, `LARP_UNIFORM_FIRST_LANE`, `LARP_LOOP_EXIT` (VGPR register spill azalması → compute shader süresinde ~%22 düşüş)
     - RX 6000 için NaN/Inf-güvenli `0x19` fast-FP math ve RDNA 2 `LARP_HEAP_NONUNIFORM`
     - `LARP_PACK_COPIES`, `LARP_SMART_TRIM`, `LARP_VIEW_RESIDENCY` (VRAM verimliliği)
     - Arka planda kayıt yazma (300–1400 ms autosave takılma çözümü) ve pause/harita sonrası renk lekesi fixi.
   - Aynı görüntü kalitesinde AMD kartlarda upstream VODKA v0.8.1’e kıyasla **~%30–33 daha yüksek ortalama FPS** ve **%27+ daha yüksek %1 low** sağlar.

3. **Son Testinizde `AliasPool` Hâlâ `1,555 MB` Kaldı:**
   - `vodka-launcher.exe` doğrudan açıldığı için `.cmd` içindeki `LARP_ALIAS_TILED=1` geçmemiş, upscaler değiştirirken VRAM 9.72 GB’a fırlayıp `R11G11B10` izolasyonu düşmüş.
   - `vodka-rdna v1.5.0-pre.2` launcher’ında **`customEnv` yerleşik** olarak `launcher-config.json` içindedir; launcher’ı doğrudan açsanız bile tüm `LARP_*` ayarları otomatik uygulanır.

4. **FSR 4.1.2 INT8 vs FSR 3.1.6 Seçeneği (Canlı F10 Geçişi):**
   - RDNA 2’de WMMA olmadığı için FSR 4.1.2 INT8 kare başına ~4–5 ms yer; FSR 3.1.6 ise ~1 ms yer.
   - `vodka-rdna` F10 menüsüne canlı **`fsr_version` (`FSR 4` ↔ `FSR 3.1`)** seçeneği ekler. Böylece görüntü kalitesi için **FSR 4 Quality**, yüksek çarpanlı XeSS FG (4x/5x/6x) için daha yüksek baz FPS gerektiğinde ise tek tıkla **FSR 3.1.6 Quality** seçilebilir.

---

## 2. XeSS Multi-Frame Generation (3x / 4x / 5x / 6x) Verimlilik Matrisi

RX 6700M (10 GB) + 1080p **144Hz / 240Hz** monitörleriniz için kalite-akıcılık dengesi:

| Çarpan | Üretilen Ara Kare | Beklenen Baz FPS *(1080p Quality)* | Ekranda Görünen FPS | Kalite / Gecikme / Verimlilik Değerlendirmesi |
| :--- | :---: | :---: | :---: | :--- |
| **3x** | 2 | ~32–40 FPS | **96–120 FPS** | En temiz görüntü, en düşük FG artefaktı, çok dengeli. |
| **4x** *(Önerilen)* | 3 | ~30–38 FPS | **120–152 FPS** | **En verimli yüksek çarpan.** 144Hz ekranı tam doldurur, `xepacing.rs` ile ~7 ms sabit kare aralığı. |
| **5x** *(Özel `LARP_XESS_FG=5`)* | 4 | ~28–35 FPS | **140–175 FPS** | 6x’ten daha hafif GPU maliyeti ve daha az ghosting ile 144Hz–240Hz arası maksimum verim. |
| **6x** *(F10 Maksimum)* | 5 | ~25–32 FPS | **150–192 FPS** | `xefg.rs` donanım/yazılım tavanı. 5 ara kare üretimi RX 6700M’de ekstra GPU zamanı harcar; 240Hz test ve akıcılık tavanı için F10’dan canlı açılabilir. |

> [!TIP]
> **Görüntüyü bozmadan en iyi sonuç için kural:** XeSS FG çarpanı arttıkça (4x/5x/6x) **baz FPS’in mümkün olduğunca yüksek (≥30–35 FPS)** olması gerekir. Aksi hâlde ara karelerde bozulma artar. Bu yüzden önce baz FPS’i **kaliteyi bozmadan** yükseltip sonra **4x / 5x** XeSS FG uygulamak en doğru yaklaşımdır.

---

## 3. Uygulama Planı (Onayınız Sonrası Adım Adım)

### Adım 1: Yedekleme ve `vodka-rdna v1.5.0-pre.2` Yükseltmesi (`D:\Antigravity\VODKA`)
- Mevcut `vodka.exe`, `vodka-launcher.exe` ve `shader-replace\` klasörleri `D:\Antigravity\VODKA\backup-v0.8.1\` altına yedeklenir (geri dönüş garantisi).
- `VGLALALA/vodka-rdna` `v1.5.0-pre.2` (`vodka-rdna-win64.zip`) indirilir ve `SHA256SUMS.txt` (`48b19a0a54d1170250a50a05d18aeef40ff205879d1894361bb9ad823f47aa76`) ile hash doğrulaması yapılır.
- `D:\Antigravity\VODKA` içine kurulur; mevcut **`mods/` (`tr_yama`, `winmm.dll`), `plugins/`, `scripts/`, `data/` (save'ler), `fsr/`, `xess/` (`libxess_fg.dll` 1.3.1.78), `D3D12/` ve `SDL3.dll`** aynen korunur.

### Adım 2: Önbellek İzolasyonu (11.4 GB DirectStorage Kopyalamadan!)
- `vodka-rdna` shader derleyicisi upstream VODKA’dan farklı AMD optimizasyonlu shader’lar ürettiği için `D:\Antigravity\VODKA\cache` ayrı tutulur (böylece `D:\launcher\VODKA`’nın önbelleği bozulmaz).
- Mevcut 11.4 GB’lık `C:\Users\Gokme\AppData\Roaming\app.skuza.vodka\cache\dstorage` klasörü `D:\Antigravity\VODKA\cache\dstorage` içine **NTFS Directory Junction** ile bağlanır → **0 MB ek disk kullanımı, 0 sn DirectStorage yeniden çözme süresi**.

### Adım 3: `launcher-config.json` (`customEnv`) + `settings.ini` Kalite Koruyucu Optimizasyonu
- **`customEnv` (Launcher’dan direkt açsanız bile her zaman aktif!):**
  - `LARP_ALIAS_TILED=1` *(~1.1 GB VRAM tasarrufu, `AliasPool` 1,555 MB → ~480 MB)*
  - `LARP_PACK_COPIES=1` *(192 KiB altı kopyaları paketler)*
  - `LARP_SMART_TRIM=1` ve `LARP_VIEW_RESIDENCY=1` *(yakın dokuları `full` tutup sadece görünmeyen uzak mip’leri boşaltır)*
  - `LARP_AMD_GLASS_PREPASS=0` *(RX 6000 sürücü çökme koruması)*
  - `LARP_RT_FAST_TRACE=1`, `LARP_IN_WORLD_PIPELINE_WORKERS=2`, `LARP_AUDIO_CORES=fast`
  - `LARP_XESS_MFG_UNLOCK=1` ve `LARP_XESS_FG_PACING=1` *(XeSS 3x–6x kilit açıcı + slot pacing)*
- **Görsel Kaliteyi Bozmayan Grafik Ayarları (`1920x1080`, `Series S`, `texture_detail = full`):**
  - `upscaler = fsr`, `upscaler_mode = quality` (`1280x720` iç çözünürlük, çamurlaşma yok)
  - `upscaler_sharpener = rcas`, `upscaler_sharpening = 0.2`
  - `draw_scale = 90%`, `crowd_density = 85%`, `traffic_density = 85%` *(görüntüyü boşaltmadan en ağır 8k–12k draw-call tepelerini törpüler)*
  - `global_illumination_quality = medium`, `mirror_quality = high`, `water_tessellation_quality = medium`, `local_shadow_quality = medium` *(RDNA 2 görsel bugları kapalı, yansıma ve doku kalitesi yüksek)*
  - Yalnızca görsel farkı çok az ama RDNA 2’de ciddi GPU zamanı yiyen efektler kısılır: `directional_shadow_quality = low`, `shadow_soft_shadows = low`, `shadow_grass_shadows = low`, `shadow_particle_shadows = off`, `volumetrics_quality = low`, `volumetrics_lighting_quality = low`, `volumetrics_raymarch_resolution_unclamped = off`, `bvh_quality = medium`, `ssro_sample_count = 2`, `rt_lod_light_shadows = off`, `rt_dynamic_shadows = off`, `motion_blur = off`.
- **4 Hazır Launcher Profili + 5x Özel Başlatıcı:**
  1. **`RX 6700M - FSR 4 Quality + XeSS 4x`** *(Önerilen: en iyi görüntü kalitesi + 120–144 FPS)*
  2. **`RX 6700M - FSR 3.1 Quality + XeSS 4x`** *(En akıcı/düşük gecikmeli 4x: +5–8 baz FPS ekstra)*
  3. **`RX 6700M - FSR 3.1 Quality + XeSS 6x (Max)`** *(F10’dan canlı 6x test tavanı)*
  4. **`Play-XeSS-5x.cmd`** *(Özel `LARP_XESS_FG=5` profili: 4 ara kare ile 4x ve 6x arası en yüksek verimli 5x mod!)*

### Adım 4: Tek Seferlik Offline Shader Hazırlığı + Doğrulama
- `vodka.exe prepare-shaders "D:\GTA6.Xbox.v1.0.2.1-CYBERLEEK" --prepare-mode balanced --console series-s` çalıştırılarak RDNA 2 optimizasyonlu shader’lar bir kez önceden hazırlanır (böylece oyuna girdiğinizde donma/bekleme olmaz).
- Tüm config şeması, `vodka.exe config`, `libxess_fg.dll` unlock uygunluğu ve başlatıcı script’ler doğrulanır.

---

## Onayınız Gereken Noktalar
1. `D:\Antigravity\VODKA` içine **`vodka-rdna v1.5.0-pre.2`** kurulumunu (mevcut v0.8.1’i `backup-v0.8.1\` klasörüne yedekleyerek) onaylıyor musunuz?
2. Varsayılan başlangıç profili hangisi olsun?
   - **A (Önerilen):** `FSR 4.1.2 Quality + XeSS 4x` *(F10’dan 3x / 4x / 6x ve FSR 3.1’e canlı geçiş + `Play-XeSS-5x.cmd` ile 5x)*
   - **B (Maksimum Akıcılık):** `FSR 3.1.6 Quality + XeSS 5x` *(en yüksek baz FPS + 5x XeSS FG)*
3. Kurulum bitince tek seferlik **offline shader hazırlamasını** (~10 dk) ben hemen arka planda başlatıp bitireyim mi, yoksa ilk açılışta launcher’dan siz mi yaparsınız?
