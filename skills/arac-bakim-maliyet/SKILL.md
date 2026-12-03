---
name: arac-bakim-maliyet
description: Ogeday araç bakım maliyet şablonunu (Dacia Duster dosyası) bir araç adıyla yükleyip yetkili servise göre doldurmamı istediğinde: bakım planı ve fiyat araştırması, Dayanak sayfası, kalibrasyon.
---

# Araç bakım maliyet şablonu

Kullanıcı `DACIA_DUSTER_ESSENTIAL_1.3_TCE_150_BG_4x4.xlsx` şablonunu yükleyip bir araç adı verdiğinde ("yetkili servise göre doldur", "%85 doğruluk istiyorum") bu akışı izle. Excel'e geçmeden önce `anthropic-skills:xlsx` becerisini yükle.

## Şablon

- **Sayfa1:** A1:M1 birleşik başlık (kullanıcının yazdığı araç adı, aynen). Satır 2 km başlıkları (B..M, 12 sütun). Satır 3-25 kalemler, sıra sabit: Motor Yağı, Yağ Filtresi, Hava Filtre, Polen Filtresi, Yakıt Filtresi, Buji, Kayış Kiti Eksantrik, Devirdaim, Kayış Gergisi Alternatör, Antifriz, Fren Hidroliği, Şanziman Yaği, Periyodik Bakım İşçilik, Fren Balata Ön, Fren Balata Arka, Fren Disk Ön (TK), Fren Disk Arka (TK), Debriyaj Seti, Fren Balata Ön İşçilik, Fren Balata Arka İşçilik, Fren Disk Ön İşçilik, Fren Disk Arka İşçilik, Debriyaj Seti İşçilik.
- **O2:P.. not bloğu:** Önceki araçtan kalan notları yeni aracın notlarıyla değiştir (araç tipi, bakım periyodu, km sütunları, her kalemin gerekçesi, fiyat durumu, fiyat tarihi, KDV, doğruluk, 180.000 km toplam ve TL/km formülleri).
- **R26:S51 eşleştirme tablosu:** Dokunma.
- Biçimler: `#,##0\ "TL"`, km `0,000\ "km"`, Calibri 10. B..M sütun genişliği 9 (#### görünmesin).
- Önce yüklenen dosyayı önceki şablonla hücre hücre karşılaştır; fark varsa kullanıcıya söyle.

## Araştırma

1. **Teknik veri:** Motor ve şanzıman tipi, yağ miktarı ve normu (üreticinin teknik veri PDF'i), ağırlık, fren yapısı. EV / PHEV / ICE ayrımı kalem listesini belirler.
2. **Türkiye bakım aralığı:** Yetkili serviste genelde 15.000 km / yıl; marka sayfası ve gerçek faturalarla teyit et.
3. **Kalem aralıkları:** Hava ve polen filtresi, buji, fren hidroliği (çoğu Avrupa markasında ilk 3. yıl, sonra 2 yılda bir), şanzıman yağı (DSG / S tronic çoğunlukla 60.000 km), antifriz, kayış veya zincir, fren aşınması (EV/PHEV'de rekuperasyon nedeniyle uzun).
4. **Fiyatlar:** İşçilik saat ücreti (marka verisi yoksa yakın premium markalarla kıyasla ve not düş), motor yağı litre fiyatı (perakende fiyat × bayi çarpanı), parçalar (Almanya orijinal liste fiyatı, KDV hariç × EUR/TL × katsayı 1,0).
5. **Kalibrasyon:** sikayetvar.com ve forumlardan aynı markanın Türkiye yetkili servis faturalarını topla (tarih, km, içerik, tutar). Bugüne endeksle: işçilik ≈ aylık %2, parça EUR/TL değişimiyle.

## Excel kurulumu

- Sayfa1 hücreleri formül olsun; hesap yeni **Dayanak** sayfasında:
  - **Parametreler** (mavi yazı, sarı zemin): fiyat tarihi, EUR/TL, parça katsayısı, işçilik TL/saat, KDV, KDV dahil mi (0/1, varsayılan 0 = KDV hariç), sütun adımı, bakım aralığı, yıllık km (30.000), kalem aralıkları, KDV çarpanı.
  - **Birim maliyetler:** € parça × kur × katsayı + saat × işçilik + sarf, ROUND(...,-1); her satırda dayanak notu.
  - **Zamanlama matrisi:** Sayfa1 ile aynı satır sırası. Olay sayısı `INT(km/aralık)-INT((km-adım)/aralık)`; zaman bazlı kalemlerde yıl × yıllık km. Altında toplam, KDV dahil karşılığı, kümülatif, TL/km ve kontrol hücresi (Sayfa1 toplamı − tablo toplamı = 0).
  - **Kalibrasyon tablosu:** Modelin 15.000 / 30.000 / 60.000 km bakım toplamları (KDV dahil) ve yanında gerçek fatura örnekleri.
  - **Kaynaklar** listesi (URL'lerle).
- Araçta olmayan veya periyodik değişimi olmayan kalemler (zincirli motor, ömürlük antifriz, ıslak çift kavrama, EV'de motor yağı vb.) 0 TL; gerekçesi not bloğunda.
- `recalc.py` ile hesapla (0 hata, kontrol hücresi 0). LibreOffice ile PDF/PNG'ye çevirip görsel kontrol yap (taşan not, #### yok).

## Teslim

- Dosya adı aracın adı olsun (örnek: `AUDI_A6_A6_allroad_e-hybrid_quattro_270kW.xlsx`); SendUserFile ile gönder.
- Kısa rapor: 180.000 km toplamı (KDV hariç ve dahil), TL/km, örnek bakım tutarları tablosu, kalibrasyon özeti, doğruluk yorumu (bakım kalemleri ≈ ±%10-15, fren kalemleri ≈ ±%30) ve bayiden teyit edilecek en önemli 3 şey.
