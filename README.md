# MELO — Native Audiophile Music Player

<p align="center">
  <strong>Audiophile-grade Hybrid & Local Music Player</strong><br>
  Flutter UI + Native Android Kotlin/C++ Audio Pipeline • Exclusive USB DAC Bit-Perfect • 32-bit Float DSP • Word-by-Word Karaoke • Horeg & Floating Visualizer
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Android%20(arm64--v8a)%20%7C%20Windows-4ADEA8?style=flat-square">
  <img alt="Version" src="https://img.shields.io/badge/Version-v1.0.1-38BDF8?style=flat-square">
  <img alt="Engine" src="https://img.shields.io/badge/Audio%20Engine-Media3%20%2B%20FFmpeg%20%2B%20Native%20USB%20Direct-A78BFA?style=flat-square">
  <img alt="Theme" src="https://img.shields.io/badge/UI-OLED%20Dark%20Mode-06070B?style=flat-square">
</p>

---

## Ringkasan

**MELO** (*Native Player*) adalah pemutar musik modern lintas-sumber yang menggabungkan antarmuka **Flutter** berdesain OLED Dark dengan mesin audio **Android Native (Media3 ExoPlayer + NextLib FFmpeg + Native C++/JNI USB Audio Driver)**. Dirancang baik untuk penikmat audio lossless/hi-res menggunakan **USB DAC eksternal secara bit-perfect**, maupun pengguna harian yang menginginkan streaming multi-layanan, lirik karaoke per suku kata, visualizer reaktif, dan fitur sosial dalam satu aplikasi.

---

## Keunggulan Utama

- **True Bit-Perfect USB DAC Pipeline:** Bypass Android OS Audio Mixer melalui driver eksklusif USB Direct (JNI) untuk seluruh Android maupun `MIXER_BEHAVIOR_BIT_PERFECT` resmi di Android 14+, dilengkapi negosiasi kapabilitas DAC otomatis, *retry guard* sebelum fallback, dan kontrol volume hardware DAC.
- **Transparansi Penuh Lewat Signal Path & Fidelity Score:** Setiap tahap pemutaran—mulai dari sumber, dekoder, DSP/AudioFX, hingga *sink* keluaran—ditampilkan secara *real-time* dari data runtime nyata (tanpa status palsu), lengkap dengan skor fidelitas **0–100**.
- **32-bit Float DSP Studio Presisi Tinggi:** Pemrosesan EQ 15-band, AutoEQ, dan efek spasial dijalankan di domain *32-bit floating point* dengan *triangular noise-shaped dithering (TPDF)* saat dikonversi ke 16-bit PCM.
- **Karaoke Kata-per-Kata Presisi (Enhanced LRC & TTML):** Mendukung lirik dengan penanda waktu per kata dan per suku kata (`[mm:ss.xxx]<mm:ss.xxx>...`), lengkap dengan sapuan visual berurutan yang tidak menyalakan dua baris sekaligus.
- **Hybrid + Offline-First dalam Satu Aplikasi:** Beralih cepat antara mode **Hybrid Stream** dan **Local Song Mode**, termasuk memutar lagu yang sudah ter-cache saat offline serta manajemen penyimpanan cerdas.
- **Auto-Update Langsung dari GitHub Releases:** Deteksi rilis baru otomatis, unduhan APK di dalam aplikasi dengan verifikasi checksum **SHA-256**, dan instalasi langsung.

---

## Fitur Lengkap

### 1. Mesin Audio Audiophile & USB DAC Bit-Perfect
- **Mode Output Eksklusif (`BitPerfectOutput`):**
  - **USB DAC (Driver Langsung / `USB_DIRECT`):** Mengambil alih endpoint USB Audio secara eksklusif via native C++ (`UsbDirect`), mendukung deteksi hot-plug, query format DAC (`UsbAudioDescriptors`), dan toggle **Lepas USB DAC Saat Jeda** (*release on pause*) agar mikrofon/telepon sistem tetap bisa digunakan saat musik dijeda.
  - **USB DAC Android 14+ (`USB_ANDROID`):** Menggunakan API resmi `AudioManager.setPreferredMixerAttributes` (`MIXER_BEHAVIOR_BIT_PERFECT`).
  - **Built-in DAC (`AAudio Exclusive`)** & jalur khusus **Jack 3.5 mm**.
  - **System Mixer (`OFF`):** Jalur standar Android dengan dukungan output **32-bit Float** presisi tinggi.
- **Proteksi & Pemulihan Jalur USB:**
  - `Float32` dibatasi ketat hanya untuk jalur internal DSP / `SYSTEM_MIXER`—tidak pernah dikirim mentah ke USB DAC yang hanya mendukung PCM integer (mis. `PCM16` / `PCM24`).
  - Mekanisme **retry singkat dengan backoff** sebelum jatuh ke `FALLBACK_OS_MIXER`, disertai `FallbackReason` terstruktur (`FORMAT_UNSUPPORTED`, `USB_CLAIM_FAILED`, `WRITE_TIMEOUT`, `HOTPLUG_REOPEN_FAILED`, `USER_DISABLED`) serta percobaan *re-lock* otomatis saat berpindah ke lagu berikutnya.
  - Fallback otomatis ke System Mixer apabila format lagu tidak didukung DAC, plus konfirmasi pemilihan output ketika perangkat eksternal (USB DAC / TWS) terdeteksi.
- **Dukungan Format & Dekoder Luas:**
  - **Lossless & Hi-Res:** FLAC, ALAC, WAV, PCM 8/16/24/32-bit, serta **DSD (`.dsf` / `.dff`)** via extractor dan dekoder DSD internal.
  - **NextLib FFmpeg Fallback:** MediaCodec tetap menjadi dekoder utama, dengan fallback otomatis ke FFmpeg untuk format khusus seperti ALAC, WMA, APE, dan AC-3.
  - **CUE Sheet Parser:** Mendukung pemutaran file lossless berbasis `.cue` menjadi trek terpisah.
- **Telemetry Audio Mendalam (*Signal Path & Stats for Nerds*):**
  - Status tunggal dari runtime snapshot (`BIT_PERFECT`, `USB_DIRECT_DECODED`, `FALLBACK_OS_MIXER`).
  - Detail lengkap: Source format & bitrate terukur (*measured kbps*), nama dekoder & output PCM, sink rate/bit-depth/encoding/buffer (`ms` & `frames`), `audioSessionId`, efek aktif (`attachedEffects`), `normalizationGainDb`, volume hardware DAC (dB), codec **Bluetooth A2DP** aktif, serta statistik pipeline (`decodedBytes`, `nonSilentBuffers`, `outputStarts`, `writeErrors`).
  - **Audio Fidelity Scorer (0–100):** Menghitung skor kemurnian sinyal sekaligus menampilkan alasan pengurangan poin (resample OS mixer, lossy source, efek aktif, fallback, dll.).

---

### 2. Equalizer Pro, DSP Studio & Efek Suara
- **Dual Equalizer Engine (Ringkas via Dropdown):**
  - **DSP 15-Band (Float 32-bit):** Band `31 Hz – 16 kHz`, Preamp, Bass/Treble shelf, Balance L/R, ratusan preset kurasi + Custom Preset, serta **AutoEQ** untuk kalibrasi profil headphone/IEM.
  - **AudioFX 10-Band (Sistem Android):** Menggunakan `Equalizer`, `BassBoost`, `Virtualizer`, dan `LoudnessEnhancer` bawaan sesi audio—handle efek dilepas penuh saat master EQ/efek dimatikan agar tidak menyebabkan penurunan gain residual.
- **Auto-Load Profil Per Perangkat Output (`EqProfileStore`):**
  - Simpan dan muat otomatis profil EQ, preset, serta konfigurasi audio berdasarkan perangkat spesifik (`Bluetooth` per nama TWS, `USB DAC` per perangkat, `Jack 3.5mm`, atau `Speaker HP`).
- **Remix, Spatial & Automix:**
  - **Efek Real-time:** Speed & Pitch independen, Preset Reverb, Bass Boost, Clarity, Spatial Widener, **Audio 8D**, **Space 3D**, dan Skip Silence.
  - **Preset Remix Cepat:** Normal, Slowed + Reverb, Nightcore, Sped Up, Daycore, Vaporwave, Audio 8D, dan Audio 3D.
  - **Smart Automix & Crossfade:** Crossfade 0–12 detik dengan analisis **BPM**, **Camelot Key**, dan kontinuitas beat (`MixAnalyzer` / `BlendContinuity`), plus pilihan mode performa analisis (`Efficient`, `Balanced`, `Performance`).
  - **Normalisasi Kenyaringan:** Target LUFS dengan level target yang bisa dipilih (`Quiet -5 dB`, `Normal 0 dB`, `Loud +5 dB`) serta opsi menahan normalisasi pada speaker internal HP.

---

### 3. Lirik Sinkron & Karaoke Kata-per-Kata
- **11 Sumber Lirik Terintegrasi:**
  `lrc.red`, `Paxsenix`, `BetterLyrics`, `LyricsPlus`, `SimpMusic`, `Unison`, `LRCLIB`, `KuGou`, `NetEase`, `YouTube Captions`, dan `YouTube Music`.
- **Format Lirik Lengkap:**
  - **Enhanced LRC Kata-per-Kata / Suku Kata:** Mendukung format `[mm:ss.xxx]<mm:ss.xxx>kata` termasuk timing suku kata rapat dan penanda akhir kata.
  - **TTML & Kugou/Paxsenix Word-Synced Parser** secara native.
  - **Multi-Line Synced & Plain Lyrics** lengkap dengan dukungan terjemahan (*paired timestamps*) dan romanisasi.
- **Animasi Karaoke Akurat:**
  - Pilihan gaya animasi **Fluid**, **Karaoke**, **Focus Zoom**, dan **Minimal** dengan pengaturan perataan (`Left`/`Center`/`Right`), ukuran font, dan glow aksen sampul album.
  - Sapuan gradien karaoke berjalan **berurutan per baris visual** sehingga lirik panjang yang ter-wrap ke 2–3 baris tidak menyala bersamaan.
- **Pick Lyrics Manually & Editor Lirik Bawaan:**
  - Cari dan pratinjau kandidat lirik dari berbagai provider sekaligus.
  - Penanda otomatis (**`Sedang tampil di player`**) pada kandidat lirik yang sedang aktif diputar.
  - **Editor Lirik (Raw LRC & Tap-Sync):** Tulis atau tempel LRC mentah (termasuk tag `<mm:ss.xxx>`), geser offset waktu global (`+/- ms`), atau sinkronkan lirik baris per baris dengan ketukan jari saat lagu diputar.

---

### 4. Sumber Musik & Manajemen Koleksi
- **Multi-Platform Streaming:**
  - **YouTube Music & Video/MV:** Pemutaran audio & video musik (bisa beralih Audio ↔ Video secara instan), resolusi video adaptif, PoToken generator, **SponsorBlock** skip segmen non-musik, track relations, dan rekomendasi personal.
  - **Auto Lossless Upgrade (Community Add-ons):** Meng-upgrade stream secara otomatis ke sumber lossless (mis. FLAC) bila tersedia melalui add-on komunitas yang dikonfigurasi pengguna.
  - **Spotify Integration:** Sinkronisasi katalog, playlist, album, radio, dan metadata loudness Spotify.
  - **SoundCloud Integration:** Login akun SoundCloud, akses Likes & Playlists, dan streaming langsung.
- **Koleksi Lokal & Server Pribadi (Self-Hosted):**
  - **Musik Lokal:** Pemindaian folder perangkat, filter folder (`LocalFolderFilterStore`), playlist lokal, manajemen tag ID3/Vorbis/MP4 + album art & lirik tertanam (`LocalAudioTagEditor`).
  - **SMB / NAS:** Penjelajahan share jaringan lokal (`SmbDiscovery`, `SmbShareBrowser`), antrean langsung, dan unduhan lagu dari NAS.
  - **Subsonic / Navidrome** & **Google Drive** sebagai pustaka musik cloud pribadi.
- **Cache, Offline & Download Manager:**
  - Unduhan lagu lengkap beserta **metadata & album art tertanam**.
  - Lagu yang sudah ter-cache selama memakai mode Hybrid otomatis tersedia di **Mode Offline** bila tersedia.
  - Batas cache audio & lirik dapat dikonfigurasi, disertai seekbar pemutar yang menampilkan posisi buffer/cache secara visual.

---

### 5. Tampilan Modern, Dynamic Island & Visualizer
- **6 Gaya Pemutar Penuh:** `Apple Music` (sampul penuh + blur/canvas), `Classic`, `Vinyl` (piringan berputar), `Horeg Mode`, `Polaroid`, dan `Lyrics First`.
- **Transisi Mini Player Bergaya Dynamic Island:** Animasi morphing mulus saat membuka dan menutup pemutar penuh (`DynamicIslandPlayerRoute`).
- **Animated Canvas Backdrop:** Dukungan sampul bergerak dari Apple Music, Spotify, Tidal, dan Community Canvas.
- **Visualizer & Horeg Mode (Canvas Engine Non-OpenGL):**
  - Visualizer spektrum real-time di layar pemutar dengan kustomisasi bentuk, sensitivitas, tinggi, dan warna adaptif album art.
  - **Horeg Mode:** Animasi *beat zoom* pada album art (mengikuti energi bass kiri) dan *edge neon wave* di sekeliling bingkai (mengikuti frekuensi kanan), lengkap dengan kustomizer khusus.
  - **Floating Overlay Visualizer & Lirik (`FloatingVisualizerService`):** Tampilkan spektrum dan lirik sinkron mengambang di atas aplikasi lain.
- **Tema & Kustomisasi UI:**
  - Tampilan selalu **OLED Dark Mode** dengan teks marquee otomatis untuk judul panjang, badge `Hi-Res` ringkas, widget layar utama (`NowPlayingWidget`), dukungan multi-bahasa (**Indonesia & English**), pilihan ikon aplikasi (`Mint`, `Ice`, `Amethyst`, `Emerald`, `Mono`), serta **Developer Setting** terkunci PIN.

---

### 6. Fitur Sosial, Integrasi & Utilitas
- **Live Chat Multi-Server:** Ruang obrolan real-time dengan dukungan rich attachments (bagikan lagu yang sedang diputar, room, EQ, atau playlist), banner Admin Info, opsi tetap terhubung hingga disconnect manual, serta manajemen pembersihan riwayat chat.
- **Listen Together (Nostr):** Dengarkan musik bersama teman secara real-time menggunakan kode room terenkripsi Schnorr/Nostr.
- **Integrasi Ekosistem:**
  - **Discord Rich Presence** (menampilkan lagu, artis, album art, dan progres pemutaran).
  - **Last.fm & ListenBrainz Scrobbling** otomatis.
  - **Chromecast** casting ke perangkat eksternal.
- **Utilitas Tambahan:**
  - **Song Comments** & **Song Recognizer** (identifikasi lagu).
  - **Sleep Timer** dengan *volume fade-out* halus dan opsi berhenti setelah *N* lagu selesai.
  - **Antrean Pintar:** Auto-scroll ke lagu yang sedang diputar, *swipe right* untuk hapus dari antrean, total durasi waktu playlist, dan *Queue Preloader* lagu berikutnya.
  - **Backup / Restore** konfigurasi & data, **Playlist Converter**, serta ekspor/impor **CSV**.
  - **Listening Stats & Recap** riwayat pemutaran.

---

## Arsitektur Teknis

```text
melo-flutter/
├── lib/
│   ├── main.dart & app.dart          # Entry point, tema OLED, routing shell
│   ├── state/melo_controller.dart    # State controller & MethodChannel bridge
│   ├── audio/audio_fidelity_scorer.dart # Kalkulator skor fidelitas sinyal (0-100)
│   ├── screens/                      # Home, Search, Library, Player, Detail, Settings
│   ├── local_mode/                   # Shell & layar khusus mode Offline / Lokal
│   ├── widgets/                      # Visualizer, Horeg, EQ/DSP, Live Chat, Editor Lirik, Update
│   ├── models/                       # Model track, SignalPath, AudioPipelineSnapshot, Lirik
│   └── desktop/                      # Backend & proxy streaming MVP untuk Windows
└── android/app/src/main/java/in/melo/
    ├── MeloBridge.kt                 # Bridge MethodChannel & EventChannel Flutter <-> Android
    ├── playback/
    │   ├── MeloPlaybackService.kt    # MediaSessionService, ExoPlayer, Automix, Normalization
    │   ├── dsp/                      # PrecisionAudioSink, DspAudioProcessor (Float32), Space3D
    │   ├── nativeout/                # UsbDirect, NativeOutputProvider, DacVolume, Keepalive
    │   ├── dsd/                      # DSD Extractor & Decoder (.dsf / .dff)
    │   └── AudioPipeline.kt          # Snapshot telemetry & pipeline tracking
    ├── data/
    │   ├── equalizer/                # EqualizerManager (AudioFX), EqProfileStore (auto-load)
    │   ├── repository/               # LyricsRepository & 11 LyricsProviders
    │   ├── youtube/, spotify/, soundcloud/, smb/, subsonic/, gdrive/, addons/
    │   ├── together/, chat/, scrobble/, discord/, update/, diagnostics/
    └── utils/                        # LyricsUtils (Enhanced LRC/Kugou), TtmlLyricsParser
```

---

## Cara Build dari Source

### Prasyarat
- **Flutter SDK** (`>= 3.13.1`)
- **Android SDK** (`compileSdk 37`, `minSdk 26`, `targetSdk 36`) + **NDK** & **CMake 3.22.1**
- **JDK 17**

### Langkah Build APK Release (ARM64)
```bash
git clone https://github.com/mazb3nu/Native-Player.git
cd Native-Player
flutter pub get
flutter build apk --release --target-platform android-arm64
```
Hasil APK berada di:
`build/app/outputs/flutter-apk/app-release.apk`

### Pembaruan Otomatis (GitHub Releases)
Aplikasi memeriksa rilis dari repositori `mazb3nu/Native-Player` (`UPDATE_REPOSITORY`). Saat menerbitkan pembaruan:
1. Buat **GitHub Release** publik (non-draft) dengan tag semver lebih tinggi (mis. `v1.0.1`).
2. Lampirkan file `.apk` sebagai *Release Asset* (disarankan menyertakan `arm64-v8a` pada nama file jika merilis multi-ABI).
3. Pengguna versi sebelumnya akan menerima notifikasi pembaruan dan dapat mengunduh serta memasang APK langsung dari menu **Updates & Changelog**.
