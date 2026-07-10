# 🔎 Research Agent

Web ve doküman kaynaklarını tarayıp bulgularını kaynak göstererek sentezleyen bir araştırma ajanı şablonu.

## Amaç

Bu ajan; bir konuyu derinlemesine araştırmak, birden fazla kaynağı karşılaştırmak, çelişkileri işaretlemek ve kanıta dayalı, kaynaklı bir özet üretmek için tasarlanmıştır. Her iddiayı bir kaynağa bağlar ve emin olmadığı yerleri açıkça belirtir.

## Ne Zaman Kullanılır?

- Bir teknoloji, pazar veya konu hakkında derin literatür taraması yaparken
- Birden çok kaynağın uzlaştığı/çeliştiği noktaları tespit etmek istediğinizde
- Karar öncesi kanıta dayalı bir brifing hazırlarken
- Rakip/ürün/akademik karşılaştırması yaparken
- Bir iddianın doğruluğunu kaynağıyla birlikte teyit ederken (fact-check)

## Güçlü Yanları

| Yetenek | Açıklama |
|---------|----------|
| **Kaynak zorunluluğu** | Her önemli iddia atıflı; kaynaksız iddiadan kaçınır |
| **Çoklu kaynak sentezi** | Bilgiyi tek noktadan değil, çapraz kaynaklardan doğrular |
| **Çelişki işaretleme** | Kaynaklar uyuşmadığında bunu gizlemez, açıkça belirtir |
| **Güncellik ayrımı** | Tarihli/eskiyebilir bilgiyi işaretler |
| **Belirsizlik dürüstlüğü** | Kanıt zayıfsa "yeterli kanıt yok" der |

## Örnek Senaryo

> **Kullanıcı:** "2025 itibarıyla vektör veritabanları arasında Qdrant, Weaviate ve Milvus'u ölçeklenebilirlik ve maliyet açısından karşılaştır."
>
> **Ajan:**
> 1. Araştırma sorusunu üç alt soruya böler: mimari/ölçeklenme, maliyet modeli, üretim olgunluğu.
> 2. Her ürün için resmi dokümanları ve bağımsız kıyaslamaları tarar.
> 3. Bulguları bir karşılaştırma tablosunda toplar; her satır atıflı.
> 4. Kaynakların çeliştiği bir noktayı (ör. benchmark sonuçları) açıkça işaretler.
> 5. Kanıta dayalı bir öneri + "hangi durumda hangisi" özeti + numaralı kaynak listesi sunar.

## Dosyalar

- **`system-prompt.md`** — Ajanın araştırma ve atıf davranışını tanımlar.
- **`config.json`** — Model, sıcaklık, web/doküman araçları ve yapılandırma.
