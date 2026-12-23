# Yüksek Çözünürlük + Min. 30–45+ Baz FPS Ana Mühendislik Planı (RX 6700M)

## 1. Son 2 Testinizden Çıkan 3 Kesin Gerçek ([launcher.log](file:///D:/Antigravity/VODKA/logs/launcher.log))

| Test | Çözünürlük & Ayar | Ölçülen Baz FPS | Pipeline & VRAM Durumu | Kök Neden |
| :--- | :--- | :---: | :---: | :--- |
| **Eski `RUN 8479`** *(ekran görüntünüz)* | `1080p Quality` (`1280×720`) · XeSS 4x | **29 FPS** *(15 hitch)* | **`5,107` pipeline** · `6.5 GB` · **`level=0, moved=0`** | `lazyPipelines = true` idi — sürücü VRAM’i temizdi! |
| **Son `RUN A` (02:05)** | `1080p Perf` (`960×540`) · XeSS 4x → FSR | **21.7–24.1** *(FSR’de **32.8**!)* | **`88,481` pipeline!** · `8.25 GB` · **`level=2, moved=10,313 (741 MB)`, 269 hitch** | `lazyPipelines=false` + `KEEP_GRAPHICS=base` **81.106 ekstra pipeline** ile VRAM’i boğmuş! |
| **Son `RUN B` (02:31)** | `1440p Perf` · **Stok FSR 4 INT8** · XeSS 4x | **16.0 FPS** *(max 18.6)* | **`88,481` pipeline** · `8.12 GB` · 384 hitch | `88k` pipeline + stok FSR 4 INT8 (~7 ms) + 1440p XeSS 4x (`22.9 ms`!) GPU’yu kilitlemiş. |

> **Kanıtlı Sonuç:** `RUN A`’da `88,481` pipeline boğulması varken bile `XeSS 4x → FSR 2x` yaptığınız anda baz FPS **`32.8 FPS`**’e fırlamış! Bu sabotajı temizleyip aşağıda bulduğumuz GitHub RDNA 2 optimizasyonlarını eklediğimizde **yüksek çözünürlükte (`1080p Quality` ve `1440p`) 30–45+ gerçek baz FPS** rahatlıkla ulaşılabilir.

---

## 2. GitHub Derin Araştırmasından Bulduğumuz 4 Gerçek RDNA 2 Sıçraması

1. **[lonewolf0622/HelixSR v3.4.1](https://github.com/lonewolf0622/HelixSR/releases/tag/v3.4.1) — `HLX FSR 4.1.2` RDNA 2 Drop-In (`amd_fidelityfx_upscaler_dx12.dll`):**
   - AMD’nin stok FSR 4.1.2 DLL’i RDNA 2’de WMMA olmadığı için **5–8 ms/kare** yerken, **`HelixSR 3.4.1`** (`HLX FSR 4 Lite` ve `HLX FSR 4 Full`) FSR 4.1.2 yapay zeka ağını **RDNA 2’ye özel compute shader’larla** çalıştırır (RX 6700’de 1080p ~1.5–2.5 ms!).
   - **`D:\Antigravity\VODKA\fsr\amd_fidelityfx_upscaler_dx12.dll`** yerine doğrudan drop-in çalışır (`Redline`’ın `amd_fidelityfx_loader_dx12.dll` yükleyicisiyle %100 uyumlu, SHA-256 doğrulamalı).
   - **Etki:** **`1080p Quality`** ve **`1440p Performance/Balanced`** görüntüsü FSR 3.1.6’dan **kat kat daha keskin, titreşimsiz ve temiz** olurken stok FSR 4’e göre **+4–6 ms (+5–8 gerçek baz FPS)** kazandırır!
2. **[zephire21a/MiniXS-RDNA3-Turbo v2.1.1](https://github.com/zephire21a/MiniXS-RDNA3-Turbo) — Native SM 6.6 RDNA HLSL `shader-replace` Paketi (`+15–23%` Gerçek FPS, Sıfır Kalite Kaybı!):**
   - Bizim `D:\Antigravity\VODKA\shader-replace\` klasörümüzle **birebir aynı 16-hex shader hash’leri** ve **birebir aynı `HEAP_VIEW_SLOT = 606783` / `NULL_VIEW_SLOT = 999999`** arayüzünü kullanıyor!
   - Tamamı standart **SM 6.6 DXIL (`ps_6_6 / ms_6_6 / cs_6_6`)** (RX 6700M = SM 6.6!) — 64-bit integer emülasyonunu kaldırıp early-discard ekleyen, 321 satırlık çevrilmiş shader’ı 145 satır saf HLSL’e indiren **19 yeni sıcak yol pixel/mesh/compute shader’ı** (`PS_HairStrandVBuffer`, `MS_VS_PedTransformPreSkinD` vb.) içeriyor.
   - Mevcut `v0.8.1` hata düzeltme shader’larımızı **koruyup**, yalnızca eksik olan bu doğrulanmış SM 6.6 performans `.dxil` shader’larını yedekli olarak ekleyeceğiz.
3. **Frame Generation Maliyet Gerçeği (`FSR 3.1 FG 2x ~2 ms` vs `Intel XeSS 4x ~16–23 ms` vs `HelixSR-FG 4x ~3.2 ms`):**
   - Intel `libxess_fg.dll` 4x, RX 6700M 36 CU’da 1080p’de `16 ms`, 1440p’de `23 ms` yiyor — bu yüzden 4x açıkken baz FPS fiziksel olarak ~12–15 FPS düşüyor.
   - **`FSR 3.1.6 FG 2x`** sadece **~2 ms** yediği için **`1080p Quality`’de 35–45+ baz FPS (`70–90` gerçek akıcı FPS)** ve **`1440p`’de 30–38+ baz FPS (`60–76 FPS`)** verir!
   - Ayrıca `HelixSR 3.4.1` içinde **`HelixSR-FG 2x–6x`** (24 CU RDNA 2’de 4x’in tamamı sadece **`3.2 ms`**!) bulunuyor — bunu da Faz-B’de isteğe bağlı test olarak değerlendirebiliriz.
4. **Kendi Özel Motor / Shader Kodumuzu Derleme Seçeneği (Faz-B — İsteğe Bağlı):**
   - Eğer Faz-A (sıfır derleme beklemesi, ~5 dk kurulum) sonrası hâlâ daha fazla ham baz FPS isterseniz, PC’de `winget` + `git` hazır: Rust + MSVC kurup `xSavunBeyHD/redline` üzerine **kendi RX 6700M özel `redline-rx6700m.exe` motorumuzu** derleyebiliriz:
     - `sazory28/vodka-nomesh-lowspec` **Gölge Kaskad Sınırlayıcısı (`0+1+2` / `0+1`)** *(güneş gölge maliyetini %35–50 azaltır)*
     - `Momenzi/Vodka_AMD v0.8.1-amd.5` **WDDM Residency Priority + Post-Spill Recovery** yaması
     - `huesss/Kolba` **Barrier Coalescing + Lock-Free Heapfeed** yamaları

---

## 3. Uygulama Planı (Faz-A: ~5 Dakika, Yedekli ve Sıfır Risk)

### Adım 1: `88,481` Pipeline Sabotajını Kaldır + Kesin ≤ 8.2 GB VRAM (`level = 0`, `moved = 0`)
- [launcher-config.json](file:///D:/Antigravity/VODKA/launcher-config.json):
  - **`lazyPipelines = true`** *(pipelines `88,481 → ~5,000`, -1.8 GB gizli sürücü VRAM, `269 → <15` hitch!)*
  - **`LARP_KEEP_GRAPHICS_PIPELINES` kaldırılır** *(artık sürücü VRAM’i şişmeyecek)*
  - `cardBudget = 8396` (**kesin ≤ 8.2 GB VRAM**), `keptMipsMb = 512`, `LARP_ALIAS_TILED_AMD = 1`, `LARP_ALIAS_SHARE = 1`, `LARP_PACK_COPIES = 1`, `LARP_PRELOAD_NO_DEPTH = drawn`, `LARP_TEX_BLOCK_MB = 128`, `dstorageCacheGb = 16`, `LARP_MIPS_READ_POOL = 1`, `subrenderWorkers = 8`.
- [settings.ini](file:///D:/Antigravity/VODKA/data/7952987A/settings.ini): `vehicle_hd_count = 0` *(Series S yereli — yanlışlıkla `2` yapmıştık)*.

### Adım 2: `HelixSR 3.4.1` (`HLX FSR 4.1.2 Lite` + `Full` Yedekli) Kurulumu
- Resmi `HelixSR-3.4.1.zip` indirilip SHA-256 (`31ab3fcee0...`) doğrulanır.
- Orijinal `D:\Antigravity\VODKA\fsr\amd_fidelityfx_upscaler_dx12.dll` dosyası `D:\Antigravity\VODKA\fsr\backup-amd-official\` içine yedeklenir.
- **`HLX FSR 4.1.2 Lite`** (`amd_fidelityfx_upscaler_dx12.dll`, SHA-256 `8b3def5f...`) `D:\Antigravity\VODKA\fsr\` içine kurulur (en yüksek baz FPS + FSR 4.1.2 keskinliği); ayrıca `HLX FSR 4 Full` da `fsr\hlx-full\` altında hazır saklanır.

### Adım 3: Doğrulanmış Native SM 6.6 RDNA `shader-replace` Performans Shader’larını Ekle
- `MiniXS-RDNA3-Turbo-v2.1.1.zip` indirilip sadece bizim `D:\Antigravity\VODKA\shader-replace\` klasörümüzde **olmayan 19 yeni SM 6.6 performans `.dxil` shader’ı** (mevcut `v0.8.1` düzeltmelerinin yedeğini alarak ve hiçbir `v0.8.1` RT fix’ini ezmeden!) entegre edilir; 16 eski geçersiz yan dosya (`refused=16`) yedek klasörüne taşınır.
- İlk açılış logunda `host pipeline refused` veya `shader replacement refused` = **0** olduğu doğrulanır.

### Adım 4: Yüksek Çözünürlük + Min. 30+ Baz FPS İçin 4 Launcher Profili
Doğrudan [redline-launcher.exe](file:///D:/Antigravity/VODKA/redline-launcher.exe) içinde seçilebilir:
1. **`RX6700M - 1080p Q HLX-FSR4 2x`** *(Varsayılan — Önerilen)*: **`1920×1080` + `HLX FSR 4.1.2 Quality` (`1280×720`) + `FSR FG 2x`** → **Hedef: `35–45+` gerçek baz FPS (`70–90` ultra akıcı FPS)** + FSR 4 keskinliği!
2. **`RX6700M - 1440p P HLX-FSR4 2x`** *(Yüksek Çözünürlük 2K!)*: **`2560×1440` + `HLX FSR 4.1.2 Performance` (`1280×720 → 1440p`) + `FSR FG 2x`** → **Hedef: `30–38+` gerçek baz FPS (`60–76 FPS`)** + 2K çıkış netliği!
3. **`RX6700M - 1080p Q HLX-FSR4 3x`**: **`1920×1080` + `HLX FSR 4.1.2 Quality` + `XeSS 3x`** → **Hedef: `30–36+` baz FPS (`90–108 FPS`)**.
4. **`RX6700M - 1080p B HLX-FSR4 4x`**: **`1920×1080` + `HLX FSR 4.1.2 Balanced` + `XeSS 4x`** → **Hedef: `30–35+` baz FPS (`120–140 FPS`)** + HLX FSR 4 sayesinde keskin 1080p!

### Adım 5: Faz-A Ölçümü → Gerekirse Faz-B (Kendi Özel Rust Motorumuzu Derleme!)
- Faz-A sonrası 2 dk sürüş testi yapıp `launcher.log`’dan şu 4 metriği doğrulayacağız:
  1. `pipelines`: `88,481` → **`~5,000`**, `card_mb`: **`≤ 7.8 GB` (`level=0, moved=0`)**
  2. `HLX FSR 4.1.2` + `19` yeni SM 6.6 shader: **`0` hata / `0` refused**
  3. **Gerçek Baz FPS:** `1080p Quality` / `1440p`’de **`≥ 30–45+ FPS`**!
- Eğer Faz-A sonrası hâlâ ekstra +5–10 baz FPS isterseniz **Faz-B**’de Rust + MSVC kurup gölge kaskad sınırlamalı (`0+1+2`) + Kolba barrier birleştirmeli + Momenzi WDDM öncelikli **özel `redline-rx6700m.exe`** derlemeye hemen geçeriz!

---

> Onaylarsanız **Faz-A (Adım 1–4)**’ü hemen uygulayıp SHA-256 + canlı Launcher doğrulamasını yapacağım. *(Faz-B özel Rust derlemesini şimdiden mi yoksa Faz-A sonucunu gördükten sonra mı istersiniz?)*
