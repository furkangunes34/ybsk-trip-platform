# YBSK Gezi Platformu

**Erzurum ve Palandöken · 19 Aralık 2026**  
Karadeniz Teknik Üniversitesi Yönetim Bilişim Sistemleri Kulübü

## Hangi sorunu çözmek istedim?

Bir otobüs dolusu öğrenci şehir merkezine vardığında herkes aynı bilgiye ihtiyaç duymuyor. Bir katılımcı kaleden sonraki durağa yürümek isterken bir diğeri dönüş saatini soruyor. Aynı sırada gezi ekibinin hangi araca kimlerin bindiğini takip etmesi gerekiyor.

Bu ihtiyaçları iki ayrı akışta ele aldım. Katılımcı, QR kodla açtığı rehberde kendi gezisini takip ediyor. Moderatör, programı güncelleyip araçlara göre yoklamayı kontrol ediyor.

## Ürün kararları

| İhtiyaç | Tercih | Gerekçe |
| --- | --- | --- |
| Toplanma saati değiştiğinde herkese ulaşmak | Günün programı, duyuru ve geri sayımı birlikte göstermek | Katılımcı, eski mesajları aramadan son buluşma bilgisini görebilsin. |
| Serbest zamanda farklı durakları gezmek | Kültür rotasını otobüsün güzergâhından ayrı tutmak | Gruptan bağımsız yürüyenler iki durak arasında yol tarifi alabilsin. |
| Birden fazla aracı yönetmek | Araç seçimi ve dönem bazlı yoklama | Moderatör, hangi aracı kontrol ettiğini ve hangi yoklamanın açık olduğunu görebilsin. |
| Kişisel ilerlemeyi takip etmek | Pasaport damgalarını tarayıcıda saklamak | Üyelik açmadan gezilen durakları işaretlemek mümkün olsun. Tarayıcı verisi silinirse damgalar da silinir. |
| Gezi anılarını bir araya getirmek | Durak albümleri, çekim görevleri ve içerik kaldırma seçenekleri | Katılımcılar kendi paylaşımlarını, moderatör ise ortak akışı yönetebilsin. |

## Benim katkım

Gezi ekibi ile katılımcıların ihtiyaçlarını belirledim, mobil ekranların akışını planladım ve yapay zekâ destekli geliştirme sürecinde öncelikleri yönettim. Özellikle kamera önizlemesi, araç seçimi, duyuru süresi ve değerlendirme zamanlaması üzerinde çalıştım.

## Kullanım senaryoları

- **Yolculuk öncesi** — Katılımcı rehberi açar, aracını seçer ve açık bir yoklama olduğunda binişini onaylar. Konum paylaşımı isteğe bağlıdır.
- **Şehir turu** — Erzurum Kalesi ve Saat Kulesi’nden Çifte Minareli Medrese’ye yürümek isteyen katılımcı, haritada bu iki noktayı seçer. Varışta pasaportuna damga ekler.
- **Buluşma** — Moderatör dönüş saatini duyurur. Katılımcılar kalan süreyi takip eder. Gezi ekibi araç bazında yoklamayı inceler.
- **Durak sonu** — İlgili değerlendirme açıldığında katılımcılar deneyimlerine puan verebilir.

## Teknik yapı ve yayın sınırı

| Katman | İşlev |
| --- | --- |
| React ve TypeScript | Mobil arayüz, rota, kamera ve pasaport |
| Sunucu ve veri tabanı | Program, duyurular, yoklama ve değerlendirmeler |
| Medya depolama | Fotoğraf ve kısa video akışı |

Bu portföy için canlı hizmetlere bağlanmadan uygulamanın gerçek arayüzünden ekran görüntüleri aldım. Ekranlardaki durak seçimleri örnektir. Depoda yalnızca tanıtım belgeleri ve görseller bulunur.

[← Ana sayfa](../README.md) &nbsp; · &nbsp; [Ekran turu](rota.md) &nbsp; · &nbsp; [English](../README.en.md)

[49 ekran görüntüsünün tamamı →](galeri.md)
