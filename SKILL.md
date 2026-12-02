---
name: animasyon
description: "Animasyon, reels, short ya da video yapma isteklerinde önce bu skill'i yükle; hangi animasyon skill'inin kullanılacağını seçer ve hepsinin ortak kurallarını (klasör, disk, dil, teslim) verir. Kullanıcı 'animasyon yap', 'reels yap', 'video yap', 'short yap', 'şu tarzda video', 'şu reel gibi bir şey' dediğinde ya da hangi animasyon skill'lerinin olduğunu sorduğunda kullan."
---

# Animasyon yönlendirici

Kullanıcı Türkçe konuşur. Kısa ve net cevap ver.

Kullanıcının 6 animasyon/video skill'i var ve tetikleyicileri çakışıyor. Bu skill doğru olanı seçer, sonra o skill'i Skill aracıyla yükleyip onun adımlarını izlersin. Aşağıdaki ortak kurallar, seçilen skill'in kurallarıyla çelişirse **bu dosya kazanır** (kullanıcının tercihi bunlar).

## 1. Hangi skill?

| İstek | Skill | Çıktı | Araç |
|---|---|---|---|
| Tarih/bilim hikâyesi, 3D kasabada 2D çizgi karakterler, "köprü videosu gibi" | `cartoon-3d-short` | 55-70 sn dikey MP4, anlatıcı sesli | three.js + Remotion |
| Bir konuyu anlatan hızlı açıklama reeli, voxel (blok) karakter + küp maskot, kelime kelime altyazı | `voxel-reels` | 30-60 sn, 1080x1920, 60 fps MP4 | three.js + Remotion |
| Belirli bir sanat stilinde kısa film/promo (suluboya, ukiyo-e, neon, yağlı boya, uydu brifingi…) ya da "hangi stiller var?" | `lemo-opuscar` | MP4 | kendi kütüphanesi (`~/lemo-opuscar`) |
| Bir şeyin nasıl çalıştığını anlatan tam ekran animasyonlu sayfa (video değil) | `full-visual` | HTML artifact | SVG/canvas |
| Tek bir sahneyi 10 farklı animasyon stiline çevirecek **prompt**'lar (Kling, Veo, Midjourney vb. için) | `animation-style-pack` | Metin prompt'lar, video yok | kullanıcının üreticisi |

Yardımcılar (kendileri video üretmez):
- `instagram-reel-reader`: kullanıcı bir Instagram linki verip "bunun gibi yap" derse önce bununla oku. Video lazımsa `yt-dlp` ile `%USERPROFILE%\Downloads\Instagram\` klasörüne indir (yt-dlp çalışıyor), kareleri ffmpeg ile çıkar.
- `watch`: YouTube vb. bir referans videoyu izlemek, metnini almak için.

**Seçemiyorsan** tek soru sor: "Hikâye anlatan çizgi film mi (cartoon-3d-short), hızlı açıklama reeli mi (voxel-reels), yoksa özel bir sanat stili mi (lemo-opuscar)?" İçerik isteği belirsizse önce konu öner, sonra skill.

## 2. Ortak kurallar (hepsi için)

**Proje klasörü:** `%USERPROFILE%\Videos\Animasyonlar\<proje-adi>\` (küçük harf, tire). Skill başka bir yer söylese de buraya kur. Bitince final MP4'ü aynı klasörde `final.mp4` olarak bırak.

**Disk (önemli):** Bilgisayarda yalnızca C: var (~150 GB boş). Remotion her bundle'da `public/` klasörünü geçici klasöre kopyalar ve silmez; `cartoon-3d-short` geliştirilirken 110 GB doldurmuştu.
- Her Remotion komutundan önce: `$env:REMOTION_TMP=$env:TEMP=$env:TMP="$env:USERPROFILE\Videos\Animasyonlar\_remotion-tmp"` (Bash'te `export REMOTION_TMP=... TEMP=... TMP=...`).
- Proje bitince ve render çalışmıyorken `_remotion-tmp` içindeki `remotion-webpack-bundle-*` ve `puppeteer_dev_chrome_profile-*` klasörlerini sil (bu klasör yalnızca bunun için var; kullanıcıya boyutunu söyle).
- Başlamadan `Get-PSDrive C` ile boş yere bak; 30 GB'ın altındaysa kullanıcıyı uyar.

**Ortam:** Windows 11, PowerShell. Node, Python 3.13, ffmpeg, yt-dlp kurulu. Chrome: `C:/Program Files/Google/Chrome/Application/chrome.exe`. Remotion'ı her projeye ayrıca kur (`npm i` proje klasöründe); global kurma. GL için `--gl=angle`.

**Dil:** Varsayılan Türkçe seslendirme ve Türkçe altyazı. `cartoon-3d-short` kendi içinde "English only, altyazı yok" der; bu, skill yazarının kendi kuralıdır. Kullanıcı dili söylemediyse senaryodan önce bir kez sor: "Türkçe mi, İngilizce mi?"

**Seslendirme:** Kullanıcının sesi ya da TTS. İki ücretsiz yerel seçenek var:
- **Chatterbox Multilingual** (daha canlı, ses klonlama, GPU): `%USERPROFILE%\Tools\chatterbox\venv\Scripts\python.exe %USERPROFILE%\Tools\chatterbox\say.py --file metin.txt out.wav --ref referans.wav --exag 0.6 --cfg 0.4` (satır başına bir cümle; `--ref` 5-15 sn temiz kayıt, kullanıcının kendi sesi olabilir; model yükleme ~30 sn, 1 sn ses ~1,3 sn). Kelime zamanı vermez: words.json için Whisper ile hizala.
- **Edge TTS** (`edge-tts`, tr-TR-AhmetNeural): kelime zamanlarını doğrudan verir, ama daha düz. Kullanıcı Edge ve Chatterbox'ı (robotik referansla) beğenmedi.
- **Türkçeye özel modeller** (`%USERPROFILE%\Tools\turkce-tts\`, her birinin kendi venv'i ve `*_dene.py` örnek betiği): seslen-tts (CPU, 16 ses, 9 duygu), FreyaTTS (GPU, hızlı), Ahenk (GPU 5,4 GB, en doğal ama yavaş). Kullanıcı hangisini seçtiyse `Konular/Animasyon ve video.md` notunda yazar; seçilmediyse sor.
- **Varsayılan (2026-11-29): Ahenk**, cümle başına duygu + İngilizce talimat (`%USERPROFILE%\Tools\turkce-tts\ahenk_duygulu.py` örnek). Kullanıcı kendi ses kaydını verirse ona geç: o kayıtla klon (Chatterbox `--ref`). Ses kaydı yoksa videoya başlamadan bir kez hatırlat.
 Kelime zamanları (`words.json`) gerekiyorsa `watch` skill'indeki WhisperX/Whisper yolunu kullan. Ücretli API (ElevenLabs vb.) kullanmadan önce sor; anahtarları asla dosyaya ya da nota yazma.

**Senaryo onayı:** Konu → kaynaklı gerçekler → hook seçenekleri → senaryo. Senaryoyu kullanıcı onaylamadan render'a geçme. Onaydan sonra sormadan bitir.

**Telif:** Başka kanalların karakterini, senaryosunu, müziğini kopyalama; referans yalnızca stil içindir. Hikâye ve karakterler bizim.

**Uzun işler:** Render'ları arka planda çalıştır (2K bir video ~10 dk). Önce düşük ölçekli birkaç kare (still) al, kendin bak, sonra tam render.

## 3. Teslim
1. `final.mp4`'ü SendUserFile ile gönder; süre, çözünürlük ve klasör yolunu tek satırda yaz.
2. Obsidian kasasına (`%USERPROFILE%\OneDrive\Belgeler\Obsidian Vault`) oturum notu yaz ve `Konular/Animasyon ve video.md` notundaki "Yapılan videolar" listesine ekle; kullanılan skill'in `Skills/<skill>.md` notuna oturumu ekle.
3. `_remotion-tmp` temizliğini yap.

## 4. Öğrenilenler (ilk proje: Emu Savaşı, 2026-11-29)
- **Ücretsiz Türkçe ses:** `edge-tts` (pip) + `tr-TR-AhmetNeural`, `WordBoundary` ile kelime zamanları doğrudan gelir (Whisper gerekmez). Cümle arası ~1,1 sn boşluk bırakır; `voice/tighten.py` gibi bir adımla boşlukları 0,3 sn'ye indir, `+20%` hız. Örnek betikler: `%USERPROFILE%\Videos\Animasyonlar\emu-savasi\voice\` (tts.py, tighten.py, captions.py).
- **Türkçe altyazı:** words.json'dan ≤4 kelimelik parçalar (captions.json), konuşulan kelime sarı; `toLocaleUpperCase("tr-TR")` kullan (İ/ı doğru çıksın).
- **Windows'ta dosya adı:** aynı klasörde yalnızca büyük/küçük harfi farklı iki dosya olamaz (`Emu.tsx` + `emu.ts` → tsc hatası).
- **Kamera:** `dolly` itişi kamerayı hedefe yaklaştırır; ön plandaki bir nesnenin (silah vb.) arkasına geçebilir. Ön plan nesnesi varsa `zoom` kullan. Billboard karakterler kameraya hep yüzünü döner; kameranın önündeki karakter kadrajı kapatır, o çekimde gizle.
- **Hız:** still ~3-6 sn/kare (paket ~40 sn); 2K render ~10-15 dk.
