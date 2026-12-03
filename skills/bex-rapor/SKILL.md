---
name: "bex-rapor"
description: "Ogeday BEX kanalının haftalık durumunu, izlenme ve abone gelişimini ya da para kazanmaya ne kadar kaldığını sorduğunda."
---

# BEX haftalık rapor

## 1. Verileri topla

Claude in Chrome ile YouTube Studio'dan (vidIQ kredisi varsa vidIQ araçları da olur). Kanal ID `UCcGlUcw1RXiQjjCQngP9kvw`. Her sayfaya `navigate` ayrı çağrı olarak, ardından bekleme + `get_page_text`.

- `studio.youtube.com/channel/UCcGlUcw1RXiQjjCQngP9kvw/analytics/tab-overview/period-default`: son 28 gün görüntüleme, izlenme süresi, abone değişimi, en iyi içerik, yeni / ara sıra / düzenli izleyici oranı.
- `.../monetization`: abone sayısı, son 90 gündeki yükleme, geçerli izlenme saati (365 gün), geçerli Shorts görüntülemesi (90 gün).
- `.../videos/short` ve `.../videos/upload`: son videoların görüntüleme ve yorum sayıları.
- Gerekirse tek video: `studio.youtube.com/video/VIDEO_ID/analytics/tab-overview/period-default` (izlemeye devam eden / kaydırıp geçen oranı).

## 2. Karşılaştır

Önceki raporu (sohbet geçmişi) bul ve haftalık değişimi hesapla. İlk ölçüm (28 Kas - 2 Ara 2026): 37 abone, 28 günde 3,1 B görüntüleme ve +1 abone, 90 günde 12 B geçerli Shorts görüntülemesi, 0 geçerli izlenme saati.

## 3. Raporu yaz (kısa)

- **Bu hafta:** görüntüleme, abone (+/-), en iyi 3 video ve neden tuttuğu (konu, başlık, yayın zamanı).
- **Abone dönüşümü:** abone kazancı / görüntüleme. Düşükse kanca, abonelik çağrısı ve seri formatı öner.
- **Para kazanma ilerlemesi** (tablo, mevcut / hedef):
  - Hayran desteği: 500 abone, 90 günde 3 herkese açık video, 365 günde 3.000 izlenme saati veya 90 günde 3 milyon Shorts görüntülemesi.
  - Reklam geliri: 1.000 abone ve 365 günde 4.000 saat veya 90 günde 10 milyon Shorts; 1 Şubat 2027'den sonraki yeni başvurularda 8.000 saat veya 20 milyon Shorts.
  - Şartları ayda bir YouTube Yardım sayfasından (support.google.com/youtube/answer/72851) teyit et.
- **Gelecek hafta için 3 somut aksiyon** (örnek: "derbiden sonra 2 saat içinde Shorts", "pazartesi uzun video").

## 4. Bitir

Açtığın sekmeleri kapat.