[English](README.md) | [Türkçe](README.tr.md)

# RetroChat

MSN Messenger ve BBM PIN sohbetinden esinlenen PIN tabanlı mesajlaşma, grup sohbeti, sesli/görüntülü arama ve mini oyun uygulaması. Telefon numarası, e-posta veya kayıt formu gerektirmez.

İlk açılışta her cihaz yerelde saklanan 8 karakterli onaltılık bir PIN, 32 karakterli cihaz anahtarı ve ECDH P-256 anahtar çifti üretir. Web/PWA olarak çalışır ve Capacitor üzerinden Android (`.apk`) ile iOS (`.ipa`) paketi olarak derlenir.

## Gizlilik ve şifreleme

İlk açılışta istemci rastgele bir 8 karakterli PIN (örneğin `2A8F9C3B`) ve yerel olarak saklanan gizli bir token üretir. Telefon numarası, e-posta veya rehber yüklemesi istenmez.

Bire bir mesajlar (metin, yanıtlar, fotoğraflar, medya bağlantıları, GPS konumları, düzenlemeler) Web Crypto ECDH (P-256), SHA-256 KDF ve AES-256-GCM (`crypto.js`) ile şifrelenir. Her arkadaş profilinde araya girme kontrolü için 12 haneli ve 4 emojili bir güvenlik parmak izi bulunur.

Çevrimiçi durum güncellemeleri yalnızca PIN'inizi ekli tutan kişilere gider. Bir kez görüntülenen medya, süreli mesaj silme (3s, 5s, 10s, 30s), herkesten silme (sunucu medyası dahil) ve isteğe bağlı 24 saatlik otomatik silme desteklenir.

Yedekler (`extras.js`) PIN'inizi, anahtarlarınızı, kişilerinizi, gruplarınızı ve sohbet geçmişinizi PBKDF2 (120.000 tur) ve AES-256-GCM ile şifrelenmiş `.rcbak` dosyasına aktarır.

## Ekran görüntüleri

### Sohbetler ve gruplar
PIN kopyalama/paylaşma kartı, durum veya Spotify çalan parça çubuğu ve açılır kapanır gruplar (`GRUPLAR`, `ONLINE`, `OFFLINE`).

<img src="screenshots/chats.png" width="320" alt="RetroChat Ana Ekran" />

### Sohbet odası
Şifreli metin, sesli not, emoji tepki, yanıt, sohbet içi arama, sabitleme, düzenleme, iletme, HTTP Range akışlı 30 MB'a kadar dosya/video, GPS kartı ve süreli medya destekler. Titreşim (Nudge) karşı tarafın ekranını sallar, ses çalar ve cihazı titretir.

<img src="screenshots/chat-room.png" width="320" alt="RetroChat Sohbet Ekranı" />

### PIN, QR kod ve grup oluşturma
8 karakterli PIN ile kişi ekleme, canlı QR okutma (`jsQR`), görselden QR içe aktarma, kendi QR kodunu gösterme ve özel simgeli grup oluşturma.

<img src="screenshots/qr-add.png" width="320" alt="RetroChat QR ve PIN Ekleme" />

### Ayarlar ve temalar
Profil, görünüm, bildirim/ses, sohbetler ve test araçlarını içerir. Gece/gündüz geçişi, yazı boyutu (`%80 - %140`), 14 hazır renk paleti, 6 zil sesi, hareketli emoji avatarlar, PIN sıfırlama ve şifreli yedekleme desteklenir.

<img src="screenshots/settings.png" width="320" alt="RetroChat Ayarlar" />

### Aramalar, bildirimler ve mini oyunlar
Sesli ve görüntülü aramalar (`webrtc.js`) dinamik STUN/TURN sunucuları (`/rtc/ice-servers`) ve Wi-Fi/mobil geçişlerinde çift yönlü ICE restart kullanır. Arka plan bildirimleri Web Push VAPID (`sw.js`, `push.js`) ve isteğe bağlı Firebase Cloud Messaging ile çalışır. Sohbet içinde gerçek zamanlı XOX, Taş-Kağıt-Makas ve Connect 4 (`games.js`) oynanabilir.

### Kurulum sayfası (`/indir`)
Android, iOS veya masaüstü cihazı algılayıp WebAPK kurulumu, Safari ana ekran adımları veya doğrudan web açılışı sunar.

<img src="screenshots/download.png" width="320" alt="RetroChat İndirme Sayfası" />

## Mimari

```mermaid
flowchart LR
    Client["Web / PWA / Capacitor (Android & iOS)"] -->|"WebSocket (ws) + ECDH/AES-256-GCM"| Server["Node.js Sunucusu (server/index.js)"]
    Client -->|"HTTP Range (/media/upload, /media/:id)"| Server
    Client <-->|"WebRTC P2P (Ses/Görüntü)"| Peer["Karşı Cihaz"]
    Server -->|"STUN/TURN (/rtc/ice-servers) & Sinyal"| Client
    Server -->|"VAPID Web Push / FCM"| Client
    Server --> Store["Atomik JSON Deposu + Çevrimdışı Kuyruk"]
```

## İndirmeler

- Android (`.apk`): [retrochat.apk](https://github.com/EmreOuzouns/RetroChat/releases/latest/download/retrochat.apk)
- iOS (`.ipa`): [retrochat.ipa](https://github.com/EmreOuzouns/RetroChat/releases/latest/download/retrochat.ipa)

## Proje yapısı

- `server/index.js`: PIN doğrulamalı Node.js + WebSocket (`ws`) sunucusu, atomik JSON deposu, HTTP Range medya uçları, grup odaları, çevrimdışı kuyruklar, Web Push/FCM ve WebRTC sinyalleşmesi.
- `www/index.html`, `www/css/style.css`: Gece/gündüz temalı tek sayfa arayüz.
- `www/js/app.js`: Sohbet arayüzü, ayarlar, temalar, emoji seçici, medya görüntüleyici ve Spotify OAuth PKCE durumu.
- `www/js/crypto.js`: Web Crypto ECDH P-256 + AES-256-GCM motoru ve güvenlik parmak izi.
- `www/js/transport.js`: Otomatik yeniden bağlanan WebSocket istemcisi ve giden kutusu kuyruğu.
- `www/js/groups.js`, `www/js/extras.js`, `www/js/webrtc.js`, `www/js/voice.js`, `www/js/games.js`, `www/js/push.js`, `www/sw.js`: Gruplar, yedekleme, aramalar, sesli not, oyunlar ve bildirimler.
- `android/`, `ios/`, `.github/workflows/build-mobile.yml`, `Dockerfile`, `railway.json`: Yerel projeler, derleme akışı ve konteyner ayarları.

## Yerel çalıştırma

```bash
git clone https://github.com/EmreOuzouns/RetroChat.git
cd RetroChat/server
npm install
npm start
```

Tarayıcıda `http://localhost:3000` (veya `http://localhost:3000/indir`) adresini açın.

## Lisans

MIT Lisansı. Ayrıntılar için [LICENSE](LICENSE) dosyasına bakabilirsiniz.
