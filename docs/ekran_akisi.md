# Ekran akışı
```mermaid
flowchart TD
 A[Servis risk listesi] --> B[Hasta detayı ve nedenler]
 B --> C[Uyarıyı değerlendir]
 B --> D[Veri hatası veya itiraz]
 C -->|Onayla / gerekçeyle reddet| E[Karar kaydı]
 D --> E
 E --> F[Yönetici paneli]
 A -.-> G[Aydınlatma]
```
