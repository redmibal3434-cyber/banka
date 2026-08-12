# Faizsiz Destek Kredisi v3
Akış:
1. Başvuru ve sınırsız sayıda farklı referans banka/limit beyanı
2. Eklenen her referans için zorunlu ayrı doğrulama
3. Tüm doğrulamalar tamamlanmadan başvuru tamamlanamaz
4. Admin panelinde referansların doğrulama durumu görünür

Demo doğrulama ekranı gerçek kart verisi toplamaz. `verify.html` içindeki "PCI Hosted Card Component Alanı",
üretimde banka veya PCI uyumlu sağlayıcının resmi hosted/iframe bileşeninin bağlanacağı yerdir.
Kart numarası, son kullanma tarihi, CVV ve OTP uygulamanın kendi JavaScript'i veya sunucusuna aktarılmamalıdır.

Dosyalar: index.html, app.js, verify.html, complete.html, admin.html
