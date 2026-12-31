<p align="center"><img src="gorsel/kapak.png" alt="Tüy" width="100%"></p>

<p align="center">
  <a href="https://github.com/KAZAN3447/tuy/releases/latest/download/rustapps.exe"><img src="https://img.shields.io/badge/Download_%C2%B7_%C4%B0ND%C4%B0R-rustapps.exe-FFB288?style=for-the-badge&labelColor=322C46" alt="Download · İndir" height="38"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/KAZAN3447/tuy?label=version%20%C2%B7%20s%C3%BCr%C3%BCm&color=FFB288&labelColor=322C46" alt="Version · Sürüm">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-62BAFF?labelColor=322C46" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/made%20with-Rust-FF828C?labelColor=322C46" alt="Rust">
</p>

<p align="center"><b><a href="#english">English</a> · <a href="#türkçe">Türkçe</a></b></p>

---

# English

**RustApps** is a small installer for light Windows programs written in Rust. Tick the ones you want:

- 🪶 **Tüy**: your WhatsApp messages and calls
- 🏝️ **Tünek**: a notch at the top of your screen, desktop widgets and live wallpapers

Each one works on its own; when both are open, your messages and calls show up in the notch.

<p align="center"><img src="gorsel/kur.png" alt="The installer: tick the programs you want" width="55%"></p>

**Tüy** ("feather" in Turkish) connects to your WhatsApp account as a linked device, without running a web browser inside. It opens fast and stays out of the way. The interface is in Turkish.

| | Memory | When idle | Size |
|:---|:---:|:---:|:---:|
| 🪶 **Tüy** | about 75 MB with the window open | 0% processor | 68 MB |
| 🏝️ **Tünek** | about 35 MB | 0% processor | 11 MB |

<sub>Measured on one computer with version 0.7.0 and sample chats; yours may differ. A live wallpaper adds about 70 MB while it plays.</sub>

### What it does

- 💬 **Chats and groups**: replies, reactions, editing, forwarding, polls, starred and pinned messages
- 📷 **Media**: photos, videos, GIFs, stickers, voice messages; photos, videos and PDFs open inside the app; PDFs show their first page in the chat, and you can copy their text, even from scans
- 📞 **Calls**: voice and video, group calls, screen sharing; see who is talking, choose your microphone and speaker
- 🕘 **Scheduled messages**: write now, send later
- 📢 **Channels**: search, follow, read
- 🔔 **Runs in the background**: notifications with quick reply; starts with Windows (you can turn this off)
- 🏝️ **A notch at the top of your screen** (Tünek): messages, calls, what's playing, volume, your games, a focus timer, to-dos, recent copies, a file shelf and screen recording, for all your programs. You pick which tabs it shows
- 🐈 **Your desktop, if you like**: widgets, 14 looks, a bar with your programs, and a cat
- 🌌 **Live wallpapers**: 31 moving scenes, from a black hole to the balloons of Cappadocia; your graphics card draws them, and they stop when nobody can see them
- 🖥️ **Kind to OLED screens**: dims the bright parts, shifts them a dot at a time, and can turn the screen black while you're away
- 🔒 **App lock**: Tüy asks for your password when it starts and after you've been away
- 🎨 **Your look**: dark or light theme, chat backgrounds, text size, keyboard shortcuts
- 🔄 **Updates itself**: only signed versions are installed

<p align="center">
  <img src="gorsel/anket.png" alt="Chat and poll" width="49%">
  <img src="gorsel/arama.png" alt="Group video call" width="49%">
</p>

<p align="center"><img src="gorsel/masaustu.png" alt="The notch, desktop widgets and the bar" width="100%"></p>

<p align="center"><img src="gorsel/canli.png" alt="Some of the live wallpapers" width="100%"></p>

<p align="center"><sub>The people and messages in the pictures are made up.</sub></p>

### Installation

1. [Download `rustapps.exe`](https://github.com/KAZAN3447/tuy/releases/latest/download/rustapps.exe), open it, choose your programs and press **Kur** (install).
2. If Windows warns about an unrecognized app: **More info → Run anyway**.
3. For Tüy: on your phone, go to **Settings → Linked devices → Link a device** and scan the code on the screen.

### Good to know

> [!WARNING]
> This is not an official WhatsApp app and is not affiliated with Meta. Using it may violate the terms of service; your account could be restricted or banned.

- Your messages are stored on your own computer, unencrypted. Don't share Tüy's data folder. The app lock protects the window, not these files.
- This is an early version; some things may not work as expected.
- This page only has the ready-to-use program; the source code is not published.

---

# Türkçe

**RustApps**, Rust ile yazılmış hafif Windows programlarını kuran küçük bir kurulum programı. İstediklerini işaretle:

- 🪶 **Tüy**: WhatsApp mesajların ve aramaların
- 🏝️ **Tünek**: ekranının üstünde çentik, masaüstü parçaları ve canlı duvar kâğıtları

Her biri tek başına çalışır; ikisi de açıksa mesajların ve aramaların çentikte görünür.

<p align="center"><img src="gorsel/kur.png" alt="Kurulum: istediğin programları işaretle" width="55%"></p>

**Tüy**, WhatsApp hesabına bağlı cihaz olarak bağlanır ve içinde tarayıcı çalıştırmaz. Hızlı açılır, bilgisayarını yormaz.

| | Bellek | Boştayken | Boyut |
|:---|:---:|:---:|:---:|
| 🪶 **Tüy** | pencere açıkken yaklaşık 75 MB | işlemci %0 | 68 MB |
| 🏝️ **Tünek** | yaklaşık 35 MB | işlemci %0 | 11 MB |

<sub>0.7.0 sürümü ve örnek sohbetlerle tek bir bilgisayarda ölçüldü; sende farklı çıkabilir. Canlı duvar kâğıdı oynarken 70 MB kadar eklenir.</sub>

### Neler var

- 💬 **Sohbetler ve gruplar**: yanıtlama, tepki, düzenleme, iletme, anket, yıldızlı ve sabitlenmiş mesajlar
- 📷 **Medya**: fotoğraf, video, GIF, çıkartma, sesli mesaj; fotoğraflar, videolar ve PDF'ler Tüy'ün içinde açılır; PDF'lerin ilk sayfası sohbette görünür, taranmış olsa da yazısı kopyalanır
- 📞 **Aramalar**: sesli ve görüntülü, grup araması, ekran paylaşma; konuşanın çerçevesi yanar, mikrofon ve hoparlör seçilir
- 🕘 **Zamanlanmış mesaj**: şimdi yaz, sonra gitsin
- 📢 **Kanallar**: ara, takip et, oku
- 🔔 **Arka planda çalışır**: bildirimden yanıt yazılır; bilgisayarla birlikte açılır (ayarlardan kapatılır)
- 🏝️ **Ekranının üstünde çentik** (Tünek): mesajlar, aramalar, çalan şarkı, ses, oyunların, odak sayacı, işler, son kopyaladıkların, dosya rafı ve ekran kaydı; bütün programlarla çalışır, sekmelerini sen seçersin
- 🐈 **İstersen masaüstün de**: parçalar, 14 görünüm, programlarının durduğu bir çubuk ve bir kedi
- 🌌 **Canlı duvar kâğıtları**: kara delikten Kapadokya'nın balonlarına, hareket eden 31 resim; ekran kartın çizer, görünmedikleri an dururlar
- 🖥️ **OLED ekrana özen**: parlak yerleri kısar, birer nokta kaydırır, sen yokken istersen ekranı karartır
- 🔒 **Uygulama kilidi**: Tüy açılırken ve bir süre dokunmayınca şifreni sorar
- 🎨 **Görünüm**: koyu ya da açık tema, sohbet arka planı, yazı boyutu, klavye kısayolları
- 🔄 **Kendini günceller**: yalnızca imzalı sürümler kurulur

### Kurulum

1. [`rustapps.exe` dosyasını indir](https://github.com/KAZAN3447/tuy/releases/latest/download/rustapps.exe), aç, programlarını seç ve **Kur**'a bas.
2. Windows "tanınmayan uygulama" derse: **Ek bilgi → Yine de çalıştır**.
3. Tüy için telefonunda **Ayarlar → Bağlı cihazlar → Cihaz bağla** ile ekrandaki kodu okut.

### Bilmen gerekenler

> [!WARNING]
> Resmî bir WhatsApp uygulaması değildir, Meta ile bağlantısı yoktur. Kullanımı hizmet şartlarına aykırı olabilir; hesabın kısıtlanabilir ya da kapatılabilir.

- Mesajların kendi bilgisayarında, şifrelenmeden saklanır. Tüy'ün veri klasörünü kimseyle paylaşma. Uygulama kilidi bu dosyaları değil, pencereyi korur.
- Bu erken bir sürüm; bazı şeyler beklediğin gibi çalışmayabilir.
- Bu sayfada yalnızca hazır program var; kaynak kodu yayınlanmadı.
