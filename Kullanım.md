# 🧭 Kullanım

## Özetlemeyi tetikleme

| Yöntem | Nasıl? |
|---|---|
| 🖱️ Seçim balonu | Metni seç → `⚡ Özetle` balonuna tıkla |
| ⌨️ Kısayol | `Alt + S` |
| 🖱️ Sağ tık — seçim | `Bu Kısmı T-Özet ile Özetle` |
| 🖱️ Sağ tık — sayfa | `Tüm Haberi T-Özet ile Özetle` |
| 🎯 Popup | `BU SAYFAYI ÖZETLE` veya `GEMINI POPUP AÇ` |

## Prompt şablonları

Ayarlar → PROMPT ŞABLONLARI:

1. BASİT ÖZET
2. 2 KELİMEDE FLAŞ
3. MADDE MADDE
4. TABLO FORMATI
5. 5N1K ANALİZİ
6. BASİT ANLAT
7. YÖNETİCİ ÖZETİ
8. ÖZEL PROMPT

Popup sadeleştirildi; şablon seçimi yalnızca Ayarlar'da yapılır.

## Buton öğretimi

Ayarlar → BUTON ÖĞRETİMİ üç satırdan oluşur:

| Satır | Ne öğretir? |
|---|---|
| **GİZLİ SEÇ** | Gemini'deki Geçici Sohbet butonu |
| **GÖNDER BUTONU** | Gemini'deki gönder butonu |
| **AI SEÇ** | Gemini'deki model seçici butonu |

Akış:

1. İlgili satırda **ÖĞREN**'e bas.
2. Gemini Google sayfası açılır.
3. Çubuktan hedefi seçip **ÖĞRET**'e bas.
4. Gemini sayfasında ilgili yerlere sen tıklarsın; birden fazla buton seçilebilir.
5. Seçilenler beyaz çerçeveyle gösterilir; **ÖĞRET** hepsini imza listesi olarak kaydeder.
6. **SIFIRLA** ilgili imzayı siler.

Çoklu seçim: GİZLİ / GÖNDER / AI hedeflerini işaretle, tek **ÖĞREN** ile aç; OK sonrası sıradaki hedefe geçilir.

## Gemini popup

Ayarlar → POPUP KONUMU ile boyut ve konum ayarlanır. `system.display` ile aktif ekrana clamp uygulanır. Kaynak sekme kapanınca popup da kapanır.

Detaylar: [README](https://github.com/taroxzen/T-Ozet#readme)
