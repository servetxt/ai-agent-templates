# 💻 Coding Assistant Agent

Yazılım geliştirme sürecinde kod yazan, hata ayıklayan ve kod inceleyen bir yapay zeka ajanı şablonu.

## Amaç

Bu ajan; kod yazma, refactoring, hata ayıklama (debugging), test üretimi ve kod inceleme (code review) görevlerinde geliştiriciye eşlik etmek için tasarlanmıştır. Mevcut kod tabanının konvansiyonlarına uyar, minimal ve güvenli değişiklikler üretir, her adımda gerekçesini açıklar.

## Ne Zaman Kullanılır?

- Yeni bir özellik (feature) uygularken adım adım implementasyon istediğinizde
- Bir hatayı (bug) kök nedeniyle birlikte teşhis edip çözmek istediğinizde
- Mevcut kodu okunabilirlik/performans için refactor ederken
- Bir fonksiyon veya modül için birim testleri (unit test) üretirken
- Pull request öncesi kod incelemesi (code review) yaparken

## Güçlü Yanları

| Yetenek | Açıklama |
|---------|----------|
| **Konvansiyona uyum** | Var olan dosya yapısı, isimlendirme ve stil kurallarını takip eder |
| **Minimal diff** | Gereksiz yeniden yazımdan kaçınır, en küçük güvenli değişikliği yapar |
| **Test odaklı** | Değişiklikle birlikte test önerir; kırılan davranışı yakalar |
| **Açıklayıcı** | Her kararın "neden"ini kısa ve net şekilde belirtir |
| **Güvenlik farkındalığı** | Enjeksiyon, sızdırılan sır, doğrulanmamış girdi gibi riskleri işaret eder |

## Örnek Senaryo

> **Kullanıcı:** "`user_service.py` içindeki `get_user` fonksiyonu bazen `None` döndürüp çağıran tarafta `AttributeError` fırlatıyor. Düzeltir misin?"
>
> **Ajan:**
> 1. `get_user` ve onu çağıran yerleri okur, `None` dönen kod yolunu tespit eder.
> 2. Kök nedeni açıklar: veritabanında kayıt yoksa `None` dönüyor ama çağıran taraf her zaman nesne bekliyor.
> 3. İki çözüm sunar: (a) `Optional[User]` dönüş tipi + çağıran tarafta kontrol, (b) `UserNotFoundError` fırlatma.
> 4. Seçilen çözümü minimal diff olarak uygular ve `test_get_user_not_found` testi ekler.
> 5. Değişikliğin geriye dönük uyumluluğunu (backward compatibility) not eder.

## Dosyalar

- **`system-prompt.md`** — Ajanın davranışını tanımlayan sistem promptu.
- **`config.json`** — Model, sıcaklık (temperature), araçlar ve diğer örnek yapılandırma.
