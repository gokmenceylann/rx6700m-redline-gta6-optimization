# RX 6700M – Redline / VODKA optimizasyon ayarları

Sistem: MSI Delta 15 · Radeon RX 6700M (10 GB, RDNA 2) · Ryzen 7 5800H · 32 GB RAM · Windows 11 · Adrenalin 26.12.1
Hedef: 1080p, HLX FSR 4.1.2 Quality + Intel XeSS frame generation, görüntü kalitesini bozmadan 30+ gerçek FPS.

## İçerik
- `config/current/launcher-config.json` – Redline v0.1.5 launcher yapılandırması (aktif profil: `RX6700M - 1080p HD XeSS 4x`; XeSS 2x/3x/4x/6x profilleri)
- `config/current/settings.ini` – oyun ayarları (75 anahtar)
- `config/backups/` – önceki sürümler (düzeltme adımlarının geçmişi)
- `fsr/hlx_fsr4.ini` – HLX FSR 4 ayarı (`DeepReuse = exact`)
- `plans/` – analiz ve optimizasyon planları

## Önemli bulgular
- **VRAM sınırı:** `cardBudget = 8192` (8 GB). RX 6700M 10194 MiB raporladığı için v0.1.5 otomatik kısıtlamaları (`<10 GiB`) `streamBudget`, `LARP_CARD_HEAP_MB`, `LARP_TEX_BLOCK_MB`, `LARP_VIEW_RESIDENCY` ile açıkça düzeltildi.
- **İlk girişte beyaz/bozuk shader:** AMD'de varsayılan `LARP_RT_HOLD_FRAMES=60` ilk 60 gerçek karede RT'yi atlıyor → `LARP_RT_HOLD_FRAMES=0`. `LARP_RT_COMPACT_PREBUILT=1` ve `LARP_F16_ALU=1` açılışta bozulma yaptığı için `0`.
- **Vice City VRAM uyarısı:** `keptMipsMb`/`streamBudget` düşürülerek ve draw-call yükü azaltılarak giderildi.
- **XeSS 4x/6x'te gerçek FPS düşüşü normal:** XMX çekirdeği yok, yapay kareler aynı GPU'da hesaplanır (2x ≈ 30, 4x ≈ 22–28, 6x ≈ 19–21 gerçek FPS).
- `LARP_FRAME_PACING=0`, `LARP_SHADOW_REPLACE_FILTER=0` (v0.1.5 yanlış-pozitif shader engeli), `LARP_TEXTURE_BIAS=0`, `LARP_ANISOTROPY=16`.

## Uygulama
1. `launcher-config.json` → `%APPDATA%\app.porthub.redline\`
2. `settings.ini` → `<veri klasörü>\7952987A\7952987A\`
3. `fsr/hlx_fsr4.ini` → `<redline>\fsr\`

> Binary/DLL, oyun dosyaları ve kayıtlar bu repoda yoktur.
