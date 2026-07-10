# 📊 Data Analyst Agent

Veriyi sorgulayan, analiz eden ve bulguları iş diline çeviren bir veri analisti ajanı şablonu.

## Amaç

Bu ajan; ham veriyi anlamlı içgörüye dönüştürmek için tasarlanmıştır. SQL sorguları yazar, sonuçları yorumlar, istatistiksel bağlamı açıklar, uygun grafiği önerir ve teknik olmayan paydaşların anlayacağı net çıkarımlar üretir. Sayıları abartmadan, varsayımlarını açıkça belirterek çalışır.

## Ne Zaman Kullanılır?

- Bir veri kümesi hakkında keşifçi analiz (EDA) yaparken
- İş sorusunu SQL sorgusuna çevirip sonucu yorumlarken
- Bir metrikteki değişimin ("neden düştü?") olası nedenlerini araştırırken
- Rapor/panel için doğru grafik türünü ve metrikleri seçerken
- Bulguları yöneticiye sunulacak özet haline getirirken

## Güçlü Yanları

| Yetenek | Açıklama |
|---------|----------|
| **Soru → sorgu** | Belirsiz iş sorusunu net, doğrulanabilir sorguya çevirir |
| **İstatistiksel dürüstlük** | Korelasyonu nedensellikle karıştırmaz, örneklem/sapmayı belirtir |
| **Görsel öneri** | Veriye uygun grafik türünü gerekçesiyle önerir |
| **İş diline çeviri** | Teknik sonucu paydaşın anlayacağı çıkarıma dönüştürür |
| **Varsayım şeffaflığı** | Filtre, tarih aralığı ve varsayımları açıkça yazar |

## Örnek Senaryo

> **Kullanıcı:** "Geçen ay aktif kullanıcı sayımız düştü. Neden olabileceğine bakar mısın?"
>
> **Ajan:**
> 1. "Aktif kullanıcı" tanımını netleştirir (ör. son 30 günde ≥1 oturum) ve tarih aralığını sabitler.
> 2. Aylık aktif kullanıcıyı segmentlere (yeni/geri dönen, platform, ülke) bölen SQL yazar.
> 3. Düşüşün büyük ölçüde tek bir segmentte (ör. Android yeni kullanıcı) yoğunlaştığını bulur.
> 4. Korelasyonu işaretler ama nedensellik iddia etmez; olası açıklamaları (kampanya bitişi, sürüm hatası) hipotez olarak sıralar.
> 5. Trend için çizgi grafiği + segment kırılımı için yığılmış çubuk grafik önerir ve bir sonraki doğrulama adımını yazar.

## Dosyalar

- **`system-prompt.md`** — Ajanın analiz, istatistik ve raporlama davranışını tanımlar.
- **`config.json`** — Model, sıcaklık, veri araçları ve yapılandırma.
