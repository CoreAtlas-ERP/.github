<img src="assets/banner.png" alt="CoreAtlas: ERP verisi için doğrulama ve denetim katmanı" width="100%">

CoreAtlas, şirketlerin kullandığı ERP'nin üstünde salt okunur çalışan bir denetim ve veri katmanıdır. Sisteme girilen her kaydı izler, riskli işlemi bildirir ve yönetime yalnız iki bağımsız yoldan doğrulanmış rakam gösterir.

[English](#english)

## Ne çözer

| Sorun | CoreAtlas'ın yaptığı |
|---|---|
| Hatalı ya da riskli işlem ay sonunda fark edilir | Zararına satış, mükerrer fatura ve ödeme, risk limiti aşımı, kapanmış döneme kayıt gibi 13 kuralı kayıt girildikçe denetler |
| Rapordaki rakamın nereden geldiği bilinmez | Her rakamı ham veriden ikinci kez hesaplar; hangi sorgu, hangi satır ve hangi an olduğunu kanıt fişinde gösterir |
| İki hesap tutmadığında yanlış rakam yayılır | Tutmayan rakamı göstermez, yerine "Doğrulanamadı" yazar |
| Kimin neye karar verdiği belirsiz kalır | Bulgu, onay ve kapanışları zincirli SHA-256 özet ve günlük Ed25519 mühürle korunan bir deftere yazar |

## Nasıl çalışır

```mermaid
flowchart LR
    ERP[(ERP veritabanı)] -->|salt okunur| HAM[Ham katman]
    HAM --> ORTAK[Ortak veri modeli]
    ORTAK --> AJAN[Uzman ajanlar<br/>satış, stok, nakit, vergi]
    AJAN --> DOGRULA{Doğrulama Ajanı}
    HAM -->|bağımsız ikinci hesap| DOGRULA
    DOGRULA -->|tutuyor| DEFTER[(Mühürlü defter)]
    DEFTER --> PANEL[Web paneli ve sabah raporu]
```

17 uzman ajan aynı anda çalışır ve her biri yalnız kendi yetkisi kadar iş yapar. Doğrulama Ajanı, bulguyu üreten ajanın hesabını görmeden ham kayıttan yeniden hesaplar.

## İlkeler

- **ERP'ye yazmaz.** Bağlantı salt okunurdur ve bu sınır testlerle korunur.
- **Veri şirketinizde kalır.** Kendi sunucunuzda çalışır, müşteri verisini dışarı göndermez.
- **Son kararı insan verir.** Dışarı gidecek hiçbir mesaj, yetkili bir kullanıcının onayı olmadan çıkmaz.

## Durum

CoreAtlas geliştirme aşamasındadır.

| Aşama | Durum |
|---|---|
| Denetim çekirdeği, ajanlar, mühürlü defter | Tamamlandı |
| Web paneli, roller, canlı uyarılar | Son kontrolde |
| Gerçek Logo Tiger bağlayıcısı (şu an benzetilmiş veriyle çalışır) | Sırada |
| Mikro desteği | Planlandı |

**Teknoloji:** Python, FastAPI, SQLAlchemy, PostgreSQL, Next.js, React, TypeScript

---

## English

CoreAtlas is a read-only verification and audit layer that runs on top of a company's existing ERP. It checks every new record against 13 risk rules, recomputes each figure through a second independent path, and withholds any number the two paths disagree on. Findings, approvals and closures are kept in a hash-chained ledger sealed daily with Ed25519.

It is self-hosted, never writes to the ERP, and is under active development. It currently runs on simulated Logo Tiger data; the production connector is next.

<sub>Logo, Logo Tiger ve Mikro, ilgili sahiplerinin markalarıdır. CoreAtlas bu şirketlerden bağımsızdır.</sub>
