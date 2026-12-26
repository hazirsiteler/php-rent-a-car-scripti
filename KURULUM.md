# Rent a Car Scripti kurulumu (cPanel)

Bu belge, [rent a car scripti](https://hazirsiteler.com/scriptler/rent-a-car-scripti) paketini kendi hostinginize nasıl kuracağınızı anlatır. Uğraşmak istemezseniz hosting bilgilerinizi iletin, [kurulumu ücretsiz yapalım](https://hazirsiteler.com/ucretsiz-kurulum).

## Gerekenler

- PHP 8.2, 8.3 ve 8.4
- MySQL veya MariaDB
- Alan adınızın hostinge yönlendirilmiş olması
- SSL sertifikası

## Adımlar

1. **PHP sürümü:** cPanel'de MultiPHP Yöneticisi ekranından alan adınız için uygun PHP sürümünü seçin.
2. **Veritabanı:** MySQL Veritabanı Sihirbazı ile veritabanı ve kullanıcı açın, kullanıcıya tüm yetkileri verin.
3. **Dosyalar:** ZIP dosyasını `public_html` içine yükleyip orada çıkarın. Dosyalar alt klasörde kalmasın.
4. **Sihirbaz:** Tarayıcıda `alanadiniz.com/install` adresini açın, veritabanı bilgilerini ve yönetici hesabını girin.
5. **Temizlik:** Kurulum bitince `install` klasörünü silin.
6. **E-posta:** Panelde SMTP bilgilerini girip deneme e-postası gönderin.

## İlk ayarlar

- Şubeleri ve teslim noktalarını girin.
- Araç sınıflarını, modelleri ve plakaları tanımlayın.
- Sezon fiyatlarını ve tek yön ücretlerini belirleyin.
- Depozito, sürücü yaşı ve kilometre şartlarını yazın.

## Sık görülen hatalar

| Belirti | Olası neden |
| --- | --- |
| 500 hatası | PHP sürümü eski ya da `.htaccess` yüklenmemiş |
| Veritabanına bağlanılamadı | Kullanıcı veritabanına eklenmemiş veya şifre yanlış |
| Sayfalar 404 veriyor | `.htaccess` eksik ya da mod_rewrite kapalı |
| E-posta gelmiyor | SMTP bilgileri girilmemiş |

[Rent a Car Scripti sayfasına dön ve satın al](https://hazirsiteler.com/scriptler/rent-a-car-scripti)
