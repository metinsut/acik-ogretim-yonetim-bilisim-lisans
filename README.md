# Açıköğretim Yönetim Bilişim Sistemleri (Lisans) – Çalışma Arşivi

Anadolu Üniversitesi AÖF **Yönetim Bilişim Sistemleri** 1. sınıf güz dönemi dersleri için final hazırlık arşivi. Ders kitapları, çıkmış sınavlar, metne çevrilmiş soru bankaları ve konu analizli çalışma planları burada.

Soru bankaları, Claude (Claude Code) ile hızlı sınav pratiği yapılacak şekilde az yer kaplayan düz metin olarak hazırlandı.

## İçerik

| Ders | Klasör | Sınavlar | Soru | Önerilen süre |
|---|---|---|---|---|
| Matematik I | [`mat`](1-sinif-guz-donemi/mat) | 2022-2026 güz | 98 | ~7 gün |
| Genel Muhasebe | [`muhasebe`](1-sinif-guz-donemi/muhasebe) | 2021-2026 güz + yaz | 219 | ~6 gün |
| İşletme İlkeleri | [`isletme`](1-sinif-guz-donemi/isletme) | 2021-2026 güz + yaz | 220 | ~5 gün |
| İktisada Giriş | [`iktisat`](1-sinif-guz-donemi/iktisat) | 2024-2026 güz + yaz | 119 | ~5 gün |
| Bilişim Teknolojileri | [`bilisim`](1-sinif-guz-donemi/bilisim) | 2022-2026 güz | 100 | ~4 gün |

Her ders klasöründe şunlar var:

- `*-Kitap.pdf`: ders kitabı
- `YYYY-YYYY-ders.pdf` (güz) ve `YYYY-yaz-ders.pdf` (yaz okulu): çıkmış final sınavları ve cevap anahtarları
- `soru-bankasi.md`: tüm sınavların A grubu soruları, tek satırda bir soru
- `calisma-plani.md`: konu dağılımı, tekrar eden sorular, ezber/formül kartı ve günlük çalışma planı

## Soru bankası formatı

```
ID|KONU|soru|şıklar|cevap|ipucu
26-10|MAT|A=[[x+1,4],[y-2,4]], B=[[-1,-z+2],[6,4]], A=B; x+y+z?|A)2 B)3 C)4 D)5 E)6|C|x=-2,y=8,z=-2
```

- **ID:** sınav yılı ve soru numarası. `26-10`, 2025-2026 güz finalinin 10. sorusu; `24y-5`, 2024 yaz okulunun 5. sorusu.
- **KONU:** kısa konu kodu. Kodların listesi her bankanın başında.
- Cevaplar resmi cevap anahtarından alındı ve kontrol edildi. İptal edilen sorular `İ`, cevabı tartışmalı olanlar `⚠` ile işaretli.

## Claude ile kullanım

Klasörde Claude Code'u açıp şunları yazman yeterli. Kurallar [`CLAUDE.md`](CLAUDE.md) dosyasında.

| Komut | Ne yapar |
|---|---|
| `karışık sınav yap muhasebe` | dersin gerçek konu dağılımıyla 20 soru sorar; cevapları `1A 2C ...` diye verirsin |
| `EKO sınavı yap` / `2024 sınavını yap` | tek konudan ya da tek yıldan soru |
| `polinomları öğret` | konuyu sınav odaklı anlatır, örnek çözer, sana soru sorar |
| `yeni soru üret` | aynı kalıpta, rakamları ya da ifadesi değiştirilmiş yeni sorular |
| `yanlışlarımı tekrar et` | `yanlislar.md`'ye kaydedilen yanlış soruları yeniden sorar |

## Not

Sınav soruları ve kitaplar Anadolu Üniversitesi'ne aittir ve burada yalnızca kişisel çalışma amacıyla tutulmaktadır.
