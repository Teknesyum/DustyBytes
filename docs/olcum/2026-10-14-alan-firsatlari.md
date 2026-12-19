# Alan Fırsatları — Sahibin Makinesi, 2026-10-14

Kaynak: SSD yükseltme araştırması sırasında C: taraması (PowerShell, `Get-ChildItem -Recurse` toplamları).
C: 931 GB, boş 179 GB. Sahibin isteği: **yer açsın, işlev kaybı olmasın.** Hiçbir şey silinmedi;
yalnız `tkc-home-*` klasörleri Teknesyum-Core `trash/` klasörüne taşındı.

## Sıfır Kayıp — Hiçbir Şey Yeniden Üretilmez, Kimse Fark Etmez

| Kalem | Boyut | Yol / Not | DustyBytes kuralı önerisi |
|---|---|---|---|
| Test artığı geçici ev klasörleri | 83,5 GB (1.718 klasör) | `%LOCALAPPDATA%\Temp\tkc-home-*` — Teknesyum-Core `test/all.js` `home()` mkdtemp, silinmiyor. Şu an `Teknesyum-Core\trash\tkc-home-20261014` içinde | Temp'te aynı önekli ≥100 klasör → "sızan test geçicisi" kümesi, tek kart |
| Canlı çekirdek dökümü | 14,37 GB | `C:\Windows\LiveKernelReports\PDCRevocation-20260916-0255.dmp` (tek dosya, 4 hafta) | LiveKernelReports'ta 7 günden eski `.dmp` → güvenli |
| Sahipsiz ajan çalışma ağaçları | ~2,8 GB | VidShrink `.claude\worktrees\` altında `git worktree list`'te olmayan: `agent-a264e4ad…`, `agent-a71dee06…`, `agent-abb5ba37…` | `.claude\worktrees\*` klasörü `git worktree list`'te yoksa → yetim |
| Arşiv projelerin derleme çıktıları | ~13 GB | `!Arşivlendi\AmeliyatListe\…\target` 8,65 · `ImageEdit\tools\.venv` 1,96 · `ProcWitness\…\bin` 1,89 · diğer bin/obj | Yolu `!Arşivlendi` / `archive` içeren projede `target`, `bin`, `obj`, `.venv`, `node_modules` → güvenli |
| Eski Temp öğeleri | ~3 GB | `quizloop-paket-*`, `lange-anestezi-7-yedek-*`, `al-kur-*` (2+ hafta) | mevcut Temp kuralı yeter (yaş eşiği) |

## Yalnız Zaman Kaybı — Bir Sonraki Kullanımda Kendiliğinden Geri Gelir

| Kalem | Boyut | Bedeli |
|---|---|---|
| Rust `target\debug\incremental` (Teknesyum-Base) | 34,3 GB | Sonraki debug derlemesi bir kez tam sürer. `target` toplamı 109,7 GB (debug 87, release 22,7) |
| Rust `target` tamamı (Teknesyum-Base + CodeXray + MurphyEngine) | 116,5 GB | Tam yeniden derleme, dakikalar. Önce `incremental` yeter |
| uv önbelleği | 10,1 GB | Paketler yeniden iner. `uv cache prune` yalnız kullanılmayanı siler |
| NVIDIA DXCache | 10,5 GB | Oyunlarda ilk açılışta gölgelendirici yeniden derlenir, kısa takılma |
| NuGet paketleri | 6,75 GB | `dotnet restore` yeniden indirir |
| npm önbelleği | 3,8 GB | `npm cache clean --force`, sonra yeniden iner |
| Gradle + cargo registry + electron + playwright | 3,3 GB | Yeniden iner |
| Chrome Service Worker + Cache + Code Cache | 1,75 GB | Siteler ilk açılışta biraz yavaş |

## Ayar — Kayıp Yalnız Kullanılmayan Bir Özellikte

| Kalem | Kazanç | Not |
|---|---|---|
| `powercfg /h /type reduced` | ~12 GB (hiberfil 25,4 GB → yaklaşık yarısı) | Hızlı Başlatma kalır, yalnız Hazırda Beklet menüsü gider |
| Chrome cihaz içi model (`OptGuideOnDeviceModel`) | 3,98 GB | Silinirse Chrome yeniden indirir; kalıcı için `chrome://flags` → Optimization Guide On Device Model kapatılmalı. Chrome yapay zekâ özellikleri gider |

## Dokunulmayacaklar

- `MurphyEngine\data` 62,2 GB, `Downloads` 17,1 GB, `VidShrink\.calisma` 7,2 GB: sahibin verisi.
- VidShrink'te `git worktree list`'te kayıtlı 6 ajan ağacı (~14 GB): bugün değişmiş, canlı olabilir.
- `AppData\Local\Temp\claude` 6,9 GB: açık Claude oturumlarının verisi.

## Toplam

- Sıfır kayıp: ~116 GB (83,5'i zaten trash'te, hafta sonunda düşer).
- Zaman kaybıyla: ~71 GB (yalnız `incremental`), `target` tamamıyla ~153 GB.
- Ayarla: ~16 GB.

## DustyBytes İçin Çıkarım

Bu makinede yerin çoğu klasik "Temp ve önbellek" değil, **geliştirici artığı**: sızan test geçicisi,
Rust `target`, yetim ajan ağacı, tek dev çekirdek dökümü. Plan'daki "geliştirici artığı (kondo tablosu)"
birimi bu dört kuralla genişletilirse bu makinede tek turda ~190 GB görünür olur.
