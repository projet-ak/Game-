# 🍬 Şeker Blok — Tetris × Şeker Patlatma Prototipi

7'den 70'e herkesin ilk saniyeden anlayıp keyifle oynayabileceği, mobil öncelikli **Tetris + Şeker Patlatma (Match-3)** hibrit oyun prototipi.

## ▶️ Çalıştırma
`index.html` dosyası tamamen bağımsızdır (sıfır dış bağımlılık, çevrimdışı çalışır). Herhangi bir tarayıcıda açarak doğrudan oynayabilirsiniz.

## 🎮 Çekirdek Mekanikler
- **8×12 Ferah Tahta:** Büyük, okunabilir ve dokunması kolay şeker bloklar.
- **Çift Patlatma Sistemi:**
  1. **Renk Eşleşmesi (Match-3+):** Yatay veya dikey olarak 3+ (isteğe bağlı 4+) aynı renk şeker yan yana gelince patlar.
  2. **Tam Satır (Tetris):** 8 hücrelik bir satır renk fark etmeksizin tamamen dolduğunda **TETRİS SATIRI!** bonusuyla temizlenir.
- **Zincirleme Kombo (Cascade):** Patlamalardan sonra üstteki şekerler bağımsız sütun yerçekimiyle esnek şekilde aşağı düşer; oluşan yeni eşleşmeler otomatik **KOMBO ×2, ×3, ×4...** başlatır.
- **Akıllı Gölge Önizleme:** Parçanın ineceği yer bir eşleşme veya satır tamamlayacaksa gölge çerçeve altın rengiyle parlar.
- **Özel Şekerler:**
  - **Çizgili Şeker (4'lü çizgi):** Bulunduğu satırı veya sütunu ışık demetiyle temizler.
  - **Şeker Bombası (L / T / kesişim):** 3×3 alanı şok dalgasıyla patlatır.
  - **Gökkuşağı Şeker (5'li çizgi veya Ateş gücü):** Tahtadaki bir rengin tamamını şimşek efektleriyle yok eder.
- **Sakla (Hold) & Sıradaki (Next):** Strateji için 1 parçayı kenara saklama.
- **Kırıcı (🔨):** Sıkışılan anlarda tek bir şekere dokunarak patlatma (seviye atladıkça yenilenir).
- **Erişilebilirlik (Renk-Kör Dostu):** Her şekerin kendi renginin yanında ayırt edici bir iç sembolü vardır (Çilek kalp, Limon yıldız, Nane yaprak, Yaban Mersini elmas, Üzüm taneleri).

## 🕹️ Kontroller
- **Mobil / Dokunmatik:**
  - Sağa / sola kaydır → Taşı
  - Tahtaya dokun → Döndür
  - Aşağı hızlı kaydır veya çift dokun → Hızlı bırak
  - Alt kısımdaki büyük başparmak dostu butonlar da aktiftir.
- **Masaüstü / Klavye:** `←` `→` taşı, `↑` / `X` / `W` döndür, `↓` hızlı indir, `Space` bırak, `C` sakla, `P` duraklat, `R` yeniden başlat.

## 🧪 Mekanik Laboratuvarı
Prototipte yer alan yan panel (mobilde ⚙️ butonu) üzerinden:
- **Oyun Modu:** Rahat (4 renk, 2-4 blok), Klasik (5 renk, 4 blok), Fırtına (hızlı + özel şeker)
- **Canlı Ayarlar:** Düşüş hızı çarpanı, renk sayısı, minimum eşleşme sayısı, blok şekli havuzu
- **Hızlı Test Butonları:** Gökkuşağı veya 3×3 Bomba gönderip zincirleme efektleri anında deneme

## 🚀 Bir Sonraki Adımlar (Mobil Yayına Doğru)
1. **Oyun Hissi & Görsel:** Özel çizilmiş mascot/tema (ör. pastane, meyve bahçesi), titreşim (`navigator.vibrate` / native haptics).
2. **Bölüm Tasarımı:** Buzlu şeker, jöle kilitli hücre, belirli renk toplama gibi 20–50 kısa el yapımı seviye.
3. **Paketleme:** Capacitor veya Phaser/Unity/Godot ile Android & iOS build, reklam/ödüllü can yerine isteğe bağlı tema/kostüm sistemi.