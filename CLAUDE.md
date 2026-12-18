# AÖF YBS çalışma klasörü
Ders PDF'leri `1-sinif-guz-donemi/<ders>/` (mat, iktisat, isletme, muhasebe, bilisim). Her klasörde çıkmış sınavlar (`YYYY-YYYY-ders.pdf` güz, `YYYY-yaz-ders.pdf` yaz) ve `... - Kitap.pdf` var.
PDF'leri tekrar okuma (pahalı); metin bankasını kullan. Kitap PDF'ini yalnızca bankada yetersiz konu için, ilgili bölümle sınırlı oku.

## Her ders için dosyalar (`1-sinif-guz-donemi/<ders>/`)
- `soru-bankasi.md`: `ID|KONU|soru|şıklar|cevap|ipucu` (ID=yıl-no, yaz sınavı için `y` ekle: `24y-5`). Başta konu kodları listesi.
- `calisma-plani.md`: İlerleme satırı; kitabın ünite sırasına göre ünite tablosu (yıllara göre soru, toplam, sınav başına, tekrar eden, Konu çalışıldı ⬜/✅, Soru çözüldü ⬜/✅ — hücrelerde detay yok); alt konular (sınavda çıkan / kitapta var ama sınavda çıkmayan); denemeler (tarih/puan); günlük plan; formül/özet kartı; notlar (analiz, sınav dağılımı). Ünite adları kitaptaki gibi, kodsuz. Ünite çalışılınca/sorular çözülünce tabloyu ve İlerleme satırını güncelle.
- `yanlislar.md`: `tarih|ID|verilen|doğru` (yoksa oluştur).

Durum: mat ✅ · muhasebe ✅ · isletme ✅ · iktisat ✅ · bilisim ✅

## Yeni ders hazırlama ("X dersini hazırla")
1. Çıkmış sınav PDF'lerini Read ile oku (çok dosya varsa 3-4'lük gruplar halinde paralel alt-ajanlara ver, scratchpad'e parça yazsınlar, sonra birleştir) (sadece A grubu + cevap anahtarı; B/C/D aynı sorular karışık).
2. Cevapları kendin kontrol et (sayısal derslerde çöz); tutarsızlığı not et. İptal soruları belirt.
3. `soru-bankasi.md` ve `calisma-plani.md` yaz (mat klasöründeki formatla aynı). Durum satırını güncelle.

## Sınav modu
- "karışık sınav yap [ders]": bankadan 20 soru, o dersin gerçek sınav konu dağılımıyla (calisma-plani.md'de). Cevap/ipucu GÖSTERME.
- "<KONU> sınavı yap", "<yıl> sınavını yap", "yanlışlarımı tekrar et" de desteklenir.
- Soruları numaralı ve şıklı yaz; kullanıcı "1A 2C ..." ile cevaplar.
- Sonra: puan, yanlışların kısa çözümü, yanlışları `yanlislar.md`'ye ekle, zayıf konuyu söyle.
- "yeni soru üret": aynı kalıpta değiştirilmiş soru, cevabı kendin doğrula.

## Konu anlatım modu ("<konu> öğret")
1. Kısa tanım (3-5 satır), sınav odaklı.
2. Bankadan o konudaki soruları göster + her birinin püf noktası.
3. 1 çözümlü örnek (adım adım).
4. Aynı kalıpta 2-3 yeni soru sor, cevabı kontrol et, yanlışta nerede takıldığını göster.
5. Ezber kısmını 1-2 satırla `calisma-plani.md` formül/özet kartına ekle.
- "daha basit anlat" → lise seviyesinden başla. "<konu> testi yap" → 5 soruluk mini test.
- İlişkili konuları birlikte anlatabilirsin (örn. polinom + türev + teğet).
