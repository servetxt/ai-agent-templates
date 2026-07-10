<div align="center">

# 🤖 AI Agent Templates

### Yapay zeka ajanları inşa etmek için hazır, kaliteli ve doğrudan kullanılabilir şablon koleksiyonu

[![Templates](https://img.shields.io/badge/Templates-5-6C5CE7?style=for-the-badge)](templates/)
[![AI](https://img.shields.io/badge/AI-Agents-00B894?style=for-the-badge)](templates/)
[![License](https://img.shields.io/badge/License-MIT-0984E3?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-E17055?style=for-the-badge)](#-katkıda-bulunma)

</div>

---

Bu repo, farklı görevler için tasarlanmış yapay zeka ajanlarının **sistem promptlarını**, **yapılandırmalarını** ve **kullanım rehberlerini** bir arada sunar. Her şablon; kopyala-yapıştır ile ChatGPT, Claude veya kendi API entegrasyonunuzda kullanılabilecek şekilde gerçek ve detaylı içerikle hazırlanmıştır. Boş yer tutucu (placeholder) yoktur — her prompt üretime hazırdır.

## ✨ Özellikler

- **5 hazır ajan kategorisi** — kodlama, araştırma, destek, veri analizi ve içerik.
- **Gerçek sistem promptları** — rol, hedefler, kısıtlar, çıktı formatı ve ton dahil, kopyala-yapıştır kullanılabilir.
- **Örnek yapılandırmalar** — model, `temperature`, `max_tokens`, araç (tool) tanımları ve guardrail alanlarıyla `config.json`.
- **Kategori başına README** — amaç, ne zaman kullanılır, güçlü yanlar ve somut örnek senaryo.
- **Platform bağımsız** — Claude, GPT-4o ve diğer LLM sağlayıcılarıyla çalışır.
- **MIT lisanslı** — kişisel ve ticari projelerde özgürce kullanın.

## 🗂️ Şablon İndeksi

| # | Şablon | Kategori | Ne İşe Yarar | Bağlantı |
|---|--------|----------|--------------|----------|
| 1 | 💻 **Coding Assistant** | `coding-assistant` | Kod yazma, hata ayıklama, refactoring, test ve kod inceleme | [İncele](templates/coding-assistant/) |
| 2 | 🔎 **Research Agent** | `research-agent` | Çok kaynaklı, kaynaklı ve kanıta dayalı araştırma sentezi | [İncele](templates/research-agent/) |
| 3 | 🎧 **Customer Support** | `customer-support` | Empatik Tier-1 destek, sorun giderme ve insana yükseltme | [İncele](templates/customer-support/) |
| 4 | 📊 **Data Analyst** | `data-analyst` | SQL sorgulama, istatistiksel yorum ve iş diline çeviri | [İncele](templates/data-analyst/) |
| 5 | ✍️ **Content Writer** | `content-writer` | Marka sesine uygun, klişe karşıtı ve CTA odaklı içerik | [İncele](templates/content-writer/) |

Her klasör şu 3 dosyayı içerir: `README.md` (amaç ve örnek senaryo), `system-prompt.md` (kullanıma hazır sistem promptu) ve `config.json` (örnek yapılandırma).

## 🚀 Nasıl Kullanılır

Her şablon iki ana parçadan oluşur: **sistem promptu** (`system-prompt.md`) ve **yapılandırma** (`config.json`). Kullanmak istediğiniz platforma göre:

### Claude (claude.ai / Console) ile

1. İlgili kategorinin `system-prompt.md` dosyasını açın.
2. İçeriği kopyalayıp Claude Console'da **System Prompt** alanına yapıştırın (veya Projects'te özel talimat olarak ekleyin).
3. `config.json` içindeki `temperature` ve `max_tokens` değerlerini ayar olarak uygulayın.
4. Konuşmaya başlayın — ajan tanımlanan rol ve kısıtlara göre davranır.

### ChatGPT (Custom GPT / Playground) ile

1. `system-prompt.md` içeriğini **Custom Instructions** veya Custom GPT'nin **Instructions** alanına yapıştırın.
2. `config.json` içinde `model` alanını uygun OpenAI modeliyle (`gpt-4o`, `fallback_model`) değiştirin.
3. Araç kullanan bir ajan kuruyorsanız `tools` bölümünü kendi fonksiyon tanımlarınıza (function calling) eşleyin.

### Kendi API entegrasyonunuz ile

```python
import json, anthropic

# 1) Yapılandırmayı ve sistem promptunu yükleyin
config = json.load(open("templates/coding-assistant/config.json"))
system_prompt = open("templates/coding-assistant/system-prompt.md").read()

# 2) İstek yapın
client = anthropic.Anthropic()
response = client.messages.create(
    model=config["model"],
    max_tokens=config["max_tokens"],
    temperature=config["temperature"],
    system=system_prompt,
    messages=[{"role": "user", "content": "get_user fonksiyonundaki None hatasını düzelt."}],
)
print(response.content[0].text)
```

> **İpucu:** `config.json` içindeki `tools` alanı örnek şemadır. Kendi çalıştırma ortamınızdaki gerçek fonksiyonlara (tool/function calling) bağlamanız gerekir.

## 🗂️ Proje Yapısı

```text
ai-agent-templates/
├── README.md
├── LICENSE
├── .gitignore
└── templates/
    ├── coding-assistant/
    │   ├── README.md
    │   ├── system-prompt.md
    │   └── config.json
    ├── research-agent/
    │   ├── README.md
    │   ├── system-prompt.md
    │   └── config.json
    ├── customer-support/
    │   ├── README.md
    │   ├── system-prompt.md
    │   └── config.json
    ├── data-analyst/
    │   ├── README.md
    │   ├── system-prompt.md
    │   └── config.json
    └── content-writer/
        ├── README.md
        ├── system-prompt.md
        └── config.json
```

## 🤝 Katkıda Bulunma

Katkılar memnuniyetle karşılanır! Yeni bir ajan şablonu eklemek için:

1. Bu repoyu fork'layın ve yeni bir dal (branch) oluşturun.
2. `templates/` altına yeni kategori klasörünüzü ekleyin; **üç dosyayı da** (`README.md`, `system-prompt.md`, `config.json`) mevcut şablonların kalite standardında hazırlayın.
3. Kök `README.md` içindeki **Şablon İndeksi** tablosuna satır ekleyin.
4. Placeholder değil, gerçek ve kullanılabilir içerik gönderdiğinizden emin olun.
5. Açıklayıcı bir başlıkla Pull Request açın.

## ⚖️ Lisans

Bu proje **MIT Lisansı** ile lisanslanmıştır. Ayrıntılar için [LICENSE](LICENSE) dosyasına bakın.

## 👤 Yazar

**Servet Kalaycı**

- 🌐 Web: [servetkalayci.com](https://servetkalayci.com)
- 💻 GitHub: [@servetxt](https://github.com/servetxt)

---

<div align="center">

Bu koleksiyon işinize yaradıysa ⭐ vermeyi unutmayın!

</div>
