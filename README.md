# FlowBridge

Farklı yazılım sistemleri arasındaki veri akışını yöneten, genişletilebilir bir entegrasyon platformu.
Bu bir **öğrenme projesidir**: her parça adım adım, mantığı anlaşılarak geliştirilir.

## Ne yapar?

1. Kaynak sistemden veri alır (REST API / Webhook)
2. Doğrular ve hedef formata dönüştürür
3. SQL Server'da saklar
4. RabbitMQ ile arka planda işler
5. Hedef sisteme iletir, başarısızsa yeniden dener
6. Tüm süreci React paneli üzerinden izlenebilir kılar

## Teknolojiler (fazlara göre)

| Faz | Konu |
|---|---|
| 0 | Ortam ve plan |
| 1 | C#, ASP.NET Core Web API |
| 2 | SQL Server, Entity Framework Core |
| 3 | API ve Webhook entegrasyonu |
| 4 | Redis |
| 5 | RabbitMQ, Background Services |
| 6 | React, TypeScript |
| 7 | xUnit, Serilog, JWT |
| 8 | Docker, CI/CD |
| 9 | Adjust entegrasyonu |
| 10 | Microsoft Dynamics 365 entegrasyonu |

## Durum

- [x] Faz 0 — Ortam kontrolü ve proje planı
- [ ] Faz 1 — C# ve ASP.NET Core Web API
