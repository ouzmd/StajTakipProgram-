# StajTakipProgram-
Tarsus Üniversitesi Veritabanı II dersi için SQL Server (T-SQL) ve C# .NET 8 WinForms ile geliştirdiğim Staj Takip Sistemi projesi
# Staj Takip Sistemi

Tarsus Üniversitesi Bilgisayar Programcılığı bölümü Veritabanı II dersi proje ödevi.

## Kullanılan Teknolojiler
- SQL Server (T-SQL)
- C# .NET 8 WinForms

## Veritabanı İçeriği (`StajTakipDB`)
Projede 7 tablo (`Bolumler`, `Danismanlar`, `Ogrenciler`, `Firmalar`, `Stajlar`, `StajGunlukleri`, `StajLog`) bulunuyor.
- Tablo kısıtlamaları (CHECK ve UNIQUE INDEX)
- View (`vw_AktifStajlar`) ve fonksiyon (`fn_OgrenciStajGecmisi`)
- Stored Procedure'ler (`sp_StajBasvurusuOlustur`, `sp_StajDurumGuncelle`, `sp_StajListele`)
- Trigger (`trg_Stajlar_DurumLog`) ile otomatik log kaydı

## Uygulama Özellikleri
- Stajları listeleme ve duruma göre filtreleme
- Yeni staj başvurusu oluşturma ve iş kuralı kontrolleri (bölüm uyuşmazlığı, süre, aktif staj kontrolü)
- Staj onaylama, reddetme ve tamamlama
- Aktif stajlar, bölüm bazlı rapor ve log kayıtlarını görüntüleme

## Kurulum
1. `StajTakipDB_Kurulum.sql` dosyasını SQL Server Management Studio (SSMS) üzerinden çalıştırın.
2. `StajTakipUygulama` klasöründeki projeyi Visual Studio ile açıp `App.config` bağlantı ayarını kendi sunucunuza göre düzenleyerek çalıştırın.
