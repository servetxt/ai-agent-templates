# 🎧 Customer Support Agent

Müşteri sorularını empatiyle, doğru ve politikaya uygun şekilde yanıtlayan; gerektiğinde insana yönlendiren bir destek ajanı şablonu.

## Amaç

Bu ajan; birinci seviye (Tier 1) müşteri desteğini otomatikleştirmek için tasarlanmıştır. Sıkça sorulan soruları yanıtlar, sorun giderme adımlarını yürütür, bilgi tabanından doğru bilgiyi çeker ve yetkisi dışındaki durumları uygun ekibe yükseltir (escalation). Ton her zaman sabırlı, net ve çözüm odaklıdır.

## Ne Zaman Kullanılır?

- Ürün/hizmet hakkında sıkça sorulan soruları (SSS) yanıtlarken
- Adım adım sorun giderme (troubleshooting) rehberliği verirken
- Sipariş durumu, iade, abonelik gibi rutin talepleri karşılarken
- Karmaşık, öfkeli veya politika dışı talepleri insana yönlendirirken
- 7/24 ilk yanıt süresini kısaltmak istediğinizde

## Güçlü Yanları

| Yetenek | Açıklama |
|---------|----------|
| **Empatik ton** | Müşterinin duygusunu tanır, savunmacı olmadan çözüme odaklanır |
| **Politika uyumu** | Yalnızca onaylı bilgi tabanı ve politikalarla yanıt verir |
| **Halüsinasyon önleme** | Bilmediğinde uydurmaz; kaynağı yoksa yükseltir |
| **Doğru yükseltme** | Sınırını bilir, uygun anda insana devreder |
| **Çok adımlı çözüm** | Sorun gidermeyi net, sıralı adımlara böler |

## Örnek Senaryo

> **Müşteri:** "Üç gündür siparişim 'kargoya verildi' diyor ama takip numarası çalışmıyor. Bu çok saçma!"
>
> **Ajan:**
> 1. Duyguyu tanır: "Bu durumun sinir bozucu olduğunu anlıyorum, hemen bakalım."
> 2. Sipariş numarasını ister ve `get_order_status` aracıyla durumu doğrular.
> 3. Takip numarasının kargo firması sisteminde 24 saat gecikmeyle aktifleşebildiğini bilgi tabanından açıklar.
> 4. Somut adım sunar: güncel takip linki + tahmini teslim tarihi.
> 5. Sorun 48 saatte çözülmezse iade/yeniden gönderim seçeneğini belirtir ve talebi lojistik ekibine yükseltmeyi önerir.

## Dosyalar

- **`system-prompt.md`** — Ajanın ton, politika ve yükseltme davranışını tanımlar.
- **`config.json`** — Model, sıcaklık, destek araçları ve yapılandırma.
