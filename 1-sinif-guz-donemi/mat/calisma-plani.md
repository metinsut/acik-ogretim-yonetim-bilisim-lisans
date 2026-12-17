# MAT-I Final Çalışma Planı

## Analiz (5 sınav, 98 soru)
| Konu | Soru | Sınavdaki yeri | Not |
|---|---|---|---|
| EKO ekonomi uyg. | 20 | her yıl 17-20 (4 soru) | başabaş, R/C/P fonk., marjinal, arz-talep denge |
| COK çok değişkenli | 15 | 14-16 (3 soru) | f(a,b), fx, fy, fxx, fyy, fxy |
| MAT matris | 13 | 10-13 | toplama/çıkarma, skalerle çarpım, çarpım, eşitlik, aij, köşegen, birim |
| TUR türev | 11 | 6-9 | kuvvet kuralı, bölüm kuralı, f'', teğet eğimi=f'(a) |
| FON fonksiyon | 9 | 1-5 | bileşke, f+g, f/g, polinom derecesi, üstel, ters, görüntü |
| SAY sayı | 8 | 1-5 | kesir→ondalık/yüzde, üslü, log kuralı, rasyonel |
| LIM limit | 8 | 6-9 | hep "yerine koy" (belirsizlik hiç çıkmadı) |
| DET determinant | 5 | 10-13 | 2x2 (ad-bc), bir kez 3x3 Sarrus |
| DOG doğru/denklem | 5 | 1-10 | eğim, 2 bilinmeyenli sistem, eşitsizlik |
| KUM küme | 4 | 1-5 | ∩, ∪, alt küme sayısı |

**En önemli bulgu:** Sorular çok tekrar ediyor. Örn. 26-7 = 24-9, 26-13 = 24-10, 26-10 = 24-12, 26-20 = 22-19, 25-7 = 23-9, 25-9 = 22-7, 25-15 = 23-16, 24-18 = 22-20, 24-19 = 22-18, 24-14 = 22-13, 25-11 = 23-10.
→ 5 sınavı tam öğrenmek finalin büyük kısmını garantiler. Sorular kolay ve hesap ağırlıklı; kitap okumaya gerek yok.

**Puan stratejisi:** EKO + COK + MAT + DET = 53/98 (%54). Önce bunlar.

## Formül kartı (ezber)
- Başabaş: x = Sabit / (Fiyat − Değişken). Başabaş fiyatı: p = Değ + Sabit/x
- R(x)=p·x · C(x)=Sabit+Değ·x · P(x)=R−C · Marjinal = türev (R', C', P')
- Denge/piyasa fiyatı: arz=talep → x bul, p'yi yerine koy. Talep doğrusu: iki noktadan eğim.
- Türev: (xⁿ)'=n·xⁿ⁻¹ · (u/v)'=(u'v−uv')/v² · teğet eğimi = f'(a)
- Kısmi türev: fx'te y sabit; fxy = önce x sonra y.
- det[[a,b],[c,d]] = ad−bc · 3x3: Sarrus · Birim matris: köşegen 1, gerisi 0
- Matris çarpımı: satır × sütun · köşegen: a11,a22,a33
- log: logₐ(bⁿ)=n·logₐb · logₐx=n ⇒ x=aⁿ · (a/b)⁻ⁿ=(b/a)ⁿ
- Yarılanma: kalan = başlangıç / 2^(t/T)
- n elemanlı kümenin r'li alt küme sayısı: C(n,r)

## Plan (~7 gün, günde 45-60 dk)
| Gün | Konu | Yap |
|---|---|---|
| 1 | EKO | formül kartı + 20 EKO sorusu; "EKO sınavı yap" |
| 2 | COK + TUR | kısmi türev kuralları; COK 15 + TUR 11 soru |
| 3 | MAT + DET | matris işlemleri; MAT 13 + DET 5 soru |
| 4 | FON + SAY + KUM + DOG + LIM | temel konular, 34 soru (hızlı) |
| 5 | Deneme 1 | 2026 + 2025 sınavlarını süreli çöz (20 soru/30 dk) |
| 6 | Deneme 2 | karışık 20 soru; yanlış konuları tekrar |
| 7 | Son tekrar | formül kartı + sadece yanlış yaptıkların |

Hedef: her denemede 17+/20.

## Komutlar (Claude'a)
- "karışık sınav yap" → 20 soru, sınav dağılımında (temel 5, lim/türev 4, matris 4, çok değ. 3, eko 4)
- "EKO sınavı yap" / "COK 10 soru" → konuya özel
- "2024 sınavını yap" → o yılın sorusu
- "yeni soru üret" → aynı kalıpta sayıları değişik yeni sorular
- "yanlışlarımı tekrar et" → yanlış-log'daki sorular
