---
name: "bex-video-yayin"
description: "Ogeday BEX YouTube kanalına video yüklediğini söylediğinde: son videoyu bul, konuşmayı oku, başlık, açıklama ve etiketleri yaz, YouTube Studio'da kaydet."
---

# BEX video yayın akışı

Kullanıcı BEX (@bexhq) kanalına video yüklediğini söylediğinde ("video yükledim", "gerisi sende") bu adımları izle. Ara soru sorma; işi bitirip kısa rapor ver.

## 1. Videoyu bul

- Kanal: BEX, kanal ID `UCcGlUcw1RXiQjjCQngP9kvw`. Aynı Google hesabında Smiled Animals da var; futbol videoları her zaman BEX'e aittir.
- Önce vidIQ: `vidiq_user_videos` (channelId yukarıdaki, limit 3). "Not enough credits" hatası gelirse vidIQ'u bırak, Claude in Chrome ile devam et.
- Chrome yolu: `studio.youtube.com/channel/UCcGlUcw1RXiQjjCQngP9kvw/videos/short` (Shorts sekmesi; uzun videolar için `/videos/upload`). En üstteki, başlığı tarih olan ve açıklaması boş video yenisidir. Video ID'yi satırdaki `/video/VIDEO_ID/edit` bağlantısından al.

## 2. Ne konuşulduğunu öğren

- vidIQ kredisi varsa `vidiq_video_transcript`.
- Yoksa `youtube.com/watch?v=VIDEO_ID` aç, videoyu JS ile hemen durdur (`document.querySelector('video').pause()`; yoksa video bitince başka videoya geçer), açıklamayı genişlet, "Transkripti göster"e tıkla. Metni `ytd-engagement-panel-section-list-renderer[target-id="PAmodern_transcript_view"]` içinden oku. Altyazı adresini doğrudan fetch etmek boş döner.
- Konuşmadaki maçı, skoru ve oyuncu adlarını web aramasıyla doğrula; otomatik altyazı isimleri bozar (örnek: "Vahovi" = Vlahović).

## 3. Metinleri yaz (Türkçe)

- **Başlık:** En fazla 100 karakter. Videonun açılış sorusu veya en iddialı cümlesi + 2-3 küçük harfli hashtag (örnek: `Galatasaray Kollanıyor mu? Vlahović'e Penaltı Neden Verilmedi? #beşiktaş #galatasaray #derbi`).
- **Açıklama:** 1-2 cümle özet (maç ve skor, yorumcunun görüşü), videoda tartışılan pozisyonlar madde madde, izleyiciye soru, "Abone olmayı unutmayın!", en altta 6-8 hashtag ve `#Shorts`. Emoji kullanma.
- **Etiketler:** 12-16 tane, toplam 500 karakteri aşmadan: takım adları, maç adı, oyuncular, hakem, "derbi yorum", "futbol yorum", "bex".

## 4. Kaydet

- vidIQ kredisi varsa `vidiq_update_video` ile title, description, tags ve `privacyStatus: public` tek çağrıda.
- Chrome yolu: `studio.youtube.com/video/VIDEO_ID/edit` → başlık alanına tıkla, ctrl+a, yeni başlığı yaz → açıklama alanına tıkla, yaz → "Gelişmiş ayarları göster" → Etiketler alanına virgülle ayırarak yaz (sona da virgül koy) → Kaydet.
- Kaydet sönükse Kitle alanı boştur: "Hayır, çocuklara özel değil"i seç. "Ücretli tanıtım" ve "Yapay zeka kullanımı" sorularını kullanıcı adına cevaplama.
- Görünürlük her zaman "Herkese açık" olmalı; değilse açık yap.
- "Değişiklikler kaydedildi" uyarısını gördükten sonra açtığın sekmeyi kapat.

## 5. Rapor

- Kısa tut: yeni başlık, açıklamanın bir cümlelik özeti, etiket sayısı, yaptığın ek ayarlar (örneğin kitle seçimi).
- Kurguyla ilgili bir not varsa tek cümle ekle (örnek: videonun sonunda "Yeah" kalmışsa son cümleden hemen sonra kesmesini öner).