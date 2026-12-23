# Faz-4 Planı: Boş 3.2 GB VRAM’i FPS’e Çevirme, +12–18 Baz FPS, Launcher İçi Profiller ve Kayıt Düzeltmesi

## 1. Ekran Görüntünüz + Log Analizi (Neden 29 Gerçek FPS ve 6.0 GB VRAM’de Kaldı?)

Son test ekran görüntünüz (`115 FPS / 29 real FPS / 34.8 ms / 1% low 16 / GPU %100 / VRAM 6.0 of 8.9 GB`) ve [launcher.log](file:///D:/Antigravity/VODKA/logs/launcher.log) verileri 4 net gerçeği gösterdi:

1. **3.2 GB VRAM Boşta Yatıyor (8 GB RX 6600 Tasarruf Bayrakları Yüzünden):**
   - `VRAM: 6.0 / 9.2 GB` (`kept_mb = 357 MB`, `AliasPool = 484 MB`, `Pipelines = 5,006`).
   - Redline’ın kaynak kodunda (`cardmem.rs:700, 722`) açıkça yazıyor: **`LARP_ALIAS_SHARE` ve `LARP_PACK_COPIES` yalnızca VRAM tasarrufu içindir; VRAM’i bol kartta her kaynağın kendi committed VRAM bloğunda olması aliasing barrier ve sayfa tablosu yükünü kaldırır!**
2. **`XeSS 4x` Tek Başına GPU’nun ~%30’unu Yiyor:**
   - Logda `XeFG pacing: 4X` zamanlayıcısı **`15.27 ms` ort. bekleme** ve **`%98.4 clamped`** gösteriyor. 36 CU’lu RX 6700M’de 3 nöral ara kare üretmek gerçek FPS’i ~38–42 bandından **23–29 FPS**’e ve **`1% low`’u 16 FPS’e** çekiyor.
3. **21 Ağır RDNA 2 GPU Shader Ayarı Hâlâ Konsol Varsayılanında:**
   - `pom_quality` (Parallax Occlusion), `tessellation`, `tree_tessellation_enabled`, `deepsurface_quality`, `directional_screen_space_shadow_quality`, `subsurface_scatter_quality`, `alpha_transmission`, `water_reflection_ssr`, `particle_quality`, `hair_simulation_quality`, `lod_scale`, `grass_lod` gibi ağır shader’lara henüz hiç dokunmadık.
   - Ayrıca küçük bir hata yakalandı: `upscaler_sharpening = 0.25` geçersiz değer olduğu için yok sayılmış (`0.1, 0.2, 0.3` geçerli).
4. **Kayıt (Save) Devam Etmeme Nedeni:**
   - Sisteminizde 2 ayrı güncel kayıt klasörü tespit edildi:
     - [D:\Antigravity\VODKA\data\7952987A\saves](file:///D:/Antigravity/VODKA/data/7952987A/saves) → `SARC0015` (`395 KB`, `22.12 01:23` — **Launcher ile açıldığında buraya kaydediyor**)
     - [D:\launcher\7952987A\7952987A\saves](file:///D:/launcher/7952987A/7952987A/saves) → `SARC0015` (`382 KB`, `21.12 23:36` — eski Redline kaydı)
   - Ayrıca eski `D:\launcher\redline` kurulumunda `ultimateEdition = false`, `addOnPack = false` iken bizde `true` açılmıştı; ve `.cmd` doğrudan başlatıcı yerine artık **sadece `redline-launcher.exe`** üzerinden açacağız.

---

## 2. Faz-4 Optimizasyon Planı (4 Katman — Kaliteyi Bozmadan)

### Katman 1: Boşta Duran 3.2 GB VRAM’i Performansa ve `1% Low` Artışına Çevir (`6.0 → ~8.0–8.3 / 9.2 GB`)
8 GB kart kısıtlamalarının tamamını kaldırıp 10 GB RX 6700M’in VRAM’ini aktif olarak kullanacağız:
- **`LARP_ALIAS_SHARE = "0"` + `LARP_ALIAS_TILED_AMD = "0"`:** Her render hedefi kendi doğrudan committed VRAM bloğuna yerleşir → D3D12 aliasing barrier beklemesi ve tiled page-table yükü sıfırlanır (+~1.1 GB VRAM kullanımı, daha temiz GPU zamanlaması).
- **`LARP_PACK_COPIES = "0"`:** Küçük kopyalar sıkıştırılmış heap yerine doğrudan committed VRAM alır (+~200 MB VRAM, daha düşük overhead).
- **`keptMipsMb = 1280` (`LARP_KEPT_MIPS_MB = "1280"`) + `LARP_SMART_TRIM = "0"` + `LARP_VIEW_RESIDENCY = "0"`:** Önbellekte sıcak tutulan doku limiti `357 MB → 1,280 MB`’a çıkarılır; sürüş sırasında dokular atılıp yeniden yüklenmez → **`1% low` (`16 → 25+`) sıçrar ve `73 ms` takılmalar düşer!**
- **`LARP_PRELOAD_NO_DEPTH = "all"` (veya `"auto"`):** Pipeline’lar baştan sıcak yüklenir (oyun içi PSO takılması sıfırlanır).
- **Hedef VRAM:** **`~8.0–8.4 GB / 9.2 GB`** (~1 GB güvenli tampon kalır, `level=0`, PCIe taşması olmaz).

### Katman 2: Kaliteyi Bozmayan 21 Yeni RDNA 2 GPU Shader Optimizasyonu (`+7–12 Gerçek Baz FPS`)
**`1920x1080`**, **`texture_detail = full`**, **`global_illumination_quality = medium`**, **`mirror_quality = high`** kesinlikle korunarak sadece ağır GPU shader maliyetleri indirilir:
- **Geometri & Yüzey:** `pom_quality = low`, `tessellation = low`, `tree_tessellation_enabled = off`, `deepsurface_quality = low`, `lod_scale = 0.75`, `grass_lod = 0.5`, `small_cull_threshold = 1`
- **Ekran-Uzayı & Işık:** `directional_screen_space_shadow_quality = 0`, `subsurface_scatter_quality = low`, `alpha_transmission = low`, `lens_flares_screen_res_div_exponent = 2`
- **Su (Mirror High Korunur — Renk Bozulması Olmaz):** `water_reflection_ssr = off`, `water_reflection_res_x = 512`, `water_reflection_res_y = 256`, `water_lighting_quality = low`, `water_simulation_quality = low`, `water_surface_wave_sim_quality = low`
- **Efekt & Detay:** `particle_quality = low`, `decal_quality = low`, `hair_simulation_quality = low`, `fur_display_quality = low`
- **Keskinleştirme Düzeltmesi:** `upscaler_sharpening = 0.3` *(geçersiz `0.25` uyarısı giderilir)*

### Katman 3: Tüm Hazır Ayarları Doğrudan Redline Launcher Profillerine Göm (CMD Yok!)
`D:\Antigravity\VODKA\redline-launcher.exe` içindeki **Profiles (Profiller)** menüsüne 5 hazır RX 6700M profili ekleyeceğiz (aktif profil `launch + settings.ini` içinde, diğer 4’ü `profiles` altında — Redline’ın kendi şemasına %100 uygun, **hiçbir `.cmd` kullanmadan** doğrudan [redline-launcher.exe](file:///D:/Antigravity/VODKA/redline-launcher.exe) ile açıp profiller arasında tek tıkla geçeceksiniz!):

| Launcher Profili | Upscaler & İç Çözünürlük | Frame Gen | Beklenen Gerçek Baz FPS | Ekranda Görünen FPS & His |
| :--- | :--- | :--- | :---: | :--- |
| **1. `RX 6700M - Max Akıcı (Balanced + XeSS 4x)`** *(Varsayılan)* | FSR 3.1.6 **Balanced** (`1120×624`, RCAS `0.3`) | **XeSS 4x** | **~36 – 45 FPS** | **145 – 180 FPS** *(yüksek baz + keskin RCAS)* |
| **2. `RX 6700M - En Yüksek Gerçek FPS (Balanced + FSR 2x)`** | FSR 3.1.6 **Balanced** (`1120×624`, RCAS `0.3`) | **FSR 3.1 FG 2x** *(~2 ms yük!)* | **~42 – 52 FPS** | **85 – 105 FPS** *(en yüksek `1% low` ve en düşük gecikme!)* |
| **3. `RX 6700M - 240Hz Ultra (Balanced + XeSS 6x)`** | FSR 3.1.6 **Balanced** (`1120×624`, RCAS `0.3`) | **XeSS 6x** | **~34 – 42 FPS** | **200 – 240 FPS** *(240 Hz ekran için)* |
| **4. `RX 6700M - Netlik Odaklı (Quality + XeSS 3x)`** | FSR 3.1.6 **Quality** (`1280×720`, RCAS `0.2`) | **XeSS 3x** | **~34 – 40 FPS** | **102 – 120 FPS** *(en net 720p→1080p)* |
| **5. `RX 6700M - FSR 4 Görsel (Balanced + XeSS 3x)`** | **FSR 4.1.2** Balanced (`1120×624`, RCAS `0.2`) | **XeSS 3x** | **~30 – 36 FPS** | **90 – 108 FPS** *(FSR 4 görüntüsü)* |

*(Not: F9 ekranındaki `Lower the upscaling mode` uyarısı doğrudan `1280×720 → 1120×624 (Balanced)` geçişiyle **+%25 GPU rahatlaması** sağladığını gösteriyor; `RCAS 0.3` keskinleştirme ile 1080p’de bulanıklık hissedilmez.)*

### Katman 4: Kayıt (Save) Senkronizasyonu ve Doğrulama
- Tüm `.cmd` bağımlılığını kaldırıp **`D:\Antigravity\VODKA\redline-launcher.exe`** üzerinden tek girişe geçeceğiz.
- `ultimateEdition` / `addOnPack` bayraklarını ve kayıt klasörünü kontrol edeceğiz:
  - Eğer istediğiniz kayıt **eski Redline’daki (`21.12 23:36`, `D:\launcher\7952987A`)** kayıt ise onu `D:\Antigravity\VODKA\data\7952987A\saves` içine yedekli olarak aktaracağız;
  - Yoksa son oynadığınız **`01:23` kaydı** zaten `D:\Antigravity\VODKA\data\7952987A\saves` içinde duruyor, Launcher `dataDir = D:\Antigravity\VODKA\data` ile doğrudan oradan devam edecek.
- **Doğrulama Hedefleri (F9 + `launcher.log`):**
  - **VRAM Kullanımı:** `6.0 GB` → **`~7.8 – 8.4 GB / 9.2 GB`** (`level=0`, sıfır taşma)
  - **Gerçek Baz FPS:** `23–29 FPS` → **`36 – 48+ FPS`**
  - **`1% Low`:** `16 FPS` → **`25 – 34+ FPS`**
  - **Kayıttan Devam:** Launcher’dan `PLAY` basınca doğrudan son kayıttan yüklenmesi doğrulanacak.

---

> Onaylarken sadece 2 kısa bilgi verirseniz hemen uygulayacağım:
> 1. **Hangi kaydınızdan devam etmek istiyorsunuz?** (`21.12 23:36` `D:\launcher\7952987A` kaydı mı, yoksa `01:23` `D:\Antigravity\VODKA` kaydı mı, yoksa başka bir klasör mü?)
> 2. **Launcher’da varsayılan (ilk seçili) profil** hangisi olsun? *(Önerim: **Profil 1: Balanced + XeSS 4x** veya en yüksek gerçek FPS için **Profil 2: Balanced + FSR 2x** — diğer 4 profil de Launcher’da tek tıkla hazır olacak.)*
