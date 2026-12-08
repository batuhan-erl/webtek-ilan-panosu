# Staj ve İş İlanı Panosu

- **Ad Soyad:** Taha Batuhan Erler
- **GitHub Pages:** https://batuhan-erl.github.io/webtek-ilan-panosu/

## Adımlar

- **Adım 0:** GitHub deposu oluşturuldu, yerel ortama alındı ve `index.html` ile GitHub Pages yayını açıldı.
- **Adım 1:** Sayfa yapısı `header`, `nav`, `main`, `section` ve `footer` öğeleriyle anlamsal HTML5 olarak kuruldu.
- **Adım 2:** Başvuru formu alanları ve HTML5 doğrulama kuralları eklendi; `form.js` ile sayfa yenilenmeden bildirim mesajı gösterimi sağlandı.
- **Adım 3:** `stil.css` içinde `--ton: 35` değişkeninden üretilen renk teması tanımlandı ve `index.html`'e bağlandı.
- **Adım 4:** İlan listesi dar ekranlarda tek sütun, geniş ekranlarda çok sütunlu duyarlı ızgara düzenine kavuşturuldu.
- **Adım 5:** `ilanlar.json` verisi (`id` 9 ve 10 dahil) oluşturuldu ve `app.js` üzerinden durum yönetimiyle kartlara dönüştürüldü.
- **Adım 6:** Alana göre seçim kutusu (`#alan`) ve pozisyon/firma araması (`#arama`) birlikte çalışacak şekilde eklendi.
- **Adım 7:** Her ilana listeye ekleme/çıkarma düğmesi konuldu, sayaç (`#liste-sayisi`) eklendi ve seçimler `localStorage` üzerinde `basvuracaklarim` anahtarıyla saklandı.
- **Adım 8:** Veri çekme işlemi `veri.js` içindeki `ilanlariGetir` modülüne taşındı ve `app.js` sayfaya `<script type="module" src="app.js"></script>` ile bağlandı.

## Yapay Zekâ Kullanımı

Kod yapısının düzenlenmesi, adım adım komutların hazırlanması ve hata ayıklama süreçlerinde yapay zekâ desteği alındı; üretilen tüm kodlar incelenip çalıştırılarak doğrulandı.
