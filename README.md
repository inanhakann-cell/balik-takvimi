# Biga & Bozcaada Balık Takvimi

Karabiga/Biga (Marmara) ve Bozcaada (Ege) için kıyıdan ve tekneden balık avı planlayıcısı.

- Canlı hava ve deniz tahmini: [Open-Meteo](https://open-meteo.com) (ücretsiz, anahtarsız)
- 7 günlük saatlik kıyı / tekne puanı, en iyi zaman pencereleri
- Rüzgâr yönüne göre en uygun mera, hedef tür, yem, takım ve yöntem önerisi
- Gün doğumu/batımı, ay evresi ve yaklaşık solunar periyotlar
- Favori meralar (⭐) ve her mera için "Yol tarifi" bağlantısı
- En iyi zamanları takvime ekleme (.ics, 1 saat önce hatırlatma) ve paylaşma
- Av günlüğü: çıkış kaydı, en verimli saat/mera/yem istatistiği, kişisel rekor, CSV yedek; mera kartlarında senin çıkış ortalaman
- Yeni arayüz: açık tema, alt sekme çubuğu (Ana Sayfa, Harita, Tahmin, Danışman, Günlük), ana sayfada "bugün en iyi mera" kartı, ikonlu kısayollar, haritada pine dokununca alttan açılan mera detayı
- Açılış ekranı (balıkçılı sahne), soldan açılan menü, haftalık çıkış kartı, köşede balıkçı maskotu
- Mera haritası (Leaflet + OpenStreetMap): pin rengi/sayısı anlık mera puanı; konumu doğrulanamayan meralar listede; kendi merani GPS ile ekleme
- Favori meraların en iyi zamanları için takvim dosyası (alarmlı), en iyi zamanları resim olarak paylaşma
- Balık Danışmanı: ücretsiz yapay zekâ (OpenRouter, yalnızca `:free` model, kendi anahtarın yalnızca telefonda, günde en çok 30 soru)
- Çıkmadan önce kontrol listesi
- Telefonda ana ekrana eklenebilir (PWA), son tahmin çevrimdışı saklanır

Tüm kayıtlar (favoriler, günlük, liste) yalnızca telefonda saklanır; sunucu, hesap ve ücret yoktur.

Uygulama: https://inanhakann-cell.github.io/balik-takvimi/

Puanlar hobi amaçlı tahmindir; resmi deniz/meteoroloji uyarılarının yerini tutmaz.

Harita: Leaflet 1.9.4 (BSD-2) `leaflet/` klasöründe; karolar © OpenStreetMap katkıcıları (yalnızca çevrimiçiyken görünür).
Mera koordinatları OpenStreetMap'ten doğrulandı; köy/liman yanındakiler yaklaşık işaretlidir.
