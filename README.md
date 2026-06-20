# Smart Campus Web Backend

Akıllı kampüs senaryoları için geliştirilmiş **ASP.NET Core 8** REST API'si. Kimlik doğrulama, akademik işlemler, yemekhane ve cüzdan, etkinlikler, IoT sensörleri ve gerçek zamanlı bildirimler tek bir çözümde bir araya getirilir.

---

## Özellikler

| Alan | Özet |
|------|------|
| **Kimlik & güvenlik** | ASP.NET Core Identity, JWT (erişim + yenileme), e-posta doğrulama, şifre sıfırlama |
| **Akademik** | Bölümler, dersler, kayıt, notlar, transkript, akademik takvim, devamsızlık, mazeret talepleri |
| **Kampüs yaşamı** | Yemekhane, menüler, yemek rezervasyonu, duyurular |
| **Ödeme & cüzdan** | Mock ödeme, İyzico entegrasyonu, webhook, cüzdan işlemleri |
| **Etkinlik & planlama** | Etkinlikler, kategoriler, sınıf ve ders programı rezervasyonları |
| **Operasyon** | Öğretim üyesi talepleri, raporlar, analitik |
| **Gerçek zamanlı** | SignalR bildirim hub'ı (`/hubs/notifications`) |
| **Arka plan** | Devamsızlık uyarıları, etkinlik hatırlatıcıları, sensör simülasyonu |
| **API kalitesi** | FluentValidation, AutoMapper, global hata yakalama, Serilog, IP tabanlı rate limiting |

---

## Mimari

```
SMARTCAMPUS.API           → HTTP, Swagger, SignalR, middleware, arka plan servisleri
SMARTCAMPUS.BusinessLayer → İş kuralları, servisler, doğrulama, eşleme
SMARTCAMPUS.DataAccessLayer → EF Core, repository'ler, migration'lar, seed
SMARTCAMPUS.EntityLayer   → Varlıklar, DTO'lar, konfigürasyon modelleri
```

---

## Gereksinimler

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [MySQL 8](https://dev.mysql.com/downloads/mysql/)
- (İsteğe bağlı) SMTP ve İyzico sandbox bilgileri

---

## Hızlı başlangıç

### 1. Depoyu klonlayın

```bash
git clone <repository-url>
cd smart-campus-web-backend
```

### 2. Yapılandırma

`appsettings.example.json` dosyasını kopyalayın:

```bash
cp SMARTCAMPUS.API/appsettings.example.json SMARTCAMPUS.API/appsettings.json
```

Aşağıdaki alanları kendi ortamınıza göre düzenleyin:

- `ConnectionStrings:DefaultConnection` → MySQL bağlantı dizesi
- `JwtSettings` → en az 32 karakterlik gizli anahtar
- `EmailSettings` → SMTP bilgileri
- `ClientSettings:Urls` → CORS için frontend kökenleri
- `IyzicoSettings` → canlı veya sandbox ödeme (isteğe bağlı)

### 3. Veritabanı

```bash
dotnet ef database update --project SMARTCAMPUS.DataAccessLayer --startup-project SMARTCAMPUS.API
```

> EF Core araçları yüklü değilse: `dotnet tool install --global dotnet-ef`

İlk çalıştırmada `DataSeeder` örnek veri ve varsayılan admin kullanıcısı oluşturur (`appsettings.example.json` içindeki `DefaultAdmin` ve `SeedData` bölümlerine bakın).

### 4. Çalıştırma

```bash
dotnet run --project SMARTCAMPUS.API
```

Geliştirme ortamında Swagger otomatik açılır: `http://localhost:5150/swagger`

---

## API ve entegrasyon

- **OpenAPI (Swagger)** → `Development` ortamında `/swagger`
- **JWT** → Swagger'da "Authorize" ile `Bearer {token}` formatında deneyin
- **SignalR** → Bildirimler: `/hubs/notifications`
- **Statik dosyalar** → `wwwroot` ve `uploads` (istek yolu: `/uploads`)

---

## Derleme

```bash
dotnet build SMARTCAMPUS.sln -c Release
```

---

## Günlükler

Serilog konsol ve günlük dosyasına yazar (`Logs/log-*.txt`). Yapılandırma için `appsettings.json` içindeki `Serilog` bölümüne bakın.

---

## Lisans

Bu proje [MIT](LICENSE) lisansı ile dağıtılmaktadır.
