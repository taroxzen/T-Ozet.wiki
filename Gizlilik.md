# 🛡️ Gizlilik

## Kısa cevap

| Endişe | Cevap |
|---|---|
| Veriler nereye gidiyor? | Sayfanın DOM metni (en fazla 40.000 karakter) ve seçtiğin şablonun prompt'u **`gemini.google.com`** adresine gider. Başka sunucu yok. |
| Özetler kaydediliyor mu? | **Hayır.** Eklenti özet geçmişi tutmaz. Gemini'de Geçici Sohbet açılır. |
| "Sıfır kayıt" ne demek? | Geçici Sohbet demektir. İçerik yine Google tarafından işlenir; eklenti çevrimdışı değildir. |
| Otomatik güncelleme var mı? | **Hayır.** Uzaktan kod, config veya update çekilmez. |
| Telemetri var mı? | **Yok.** Kullanım istatistiği, hata raporu, kimlik takibi gönderilmez. |
| Fontlar dışarıdan mı? | Evet, `fonts.googleapis.com` / `fonts.gstatic.com`. Engellenirse sistem fontlarına düşer. |
| Yerel veriler nerede? | Şablon, popup konumu ve buton imzaları yalnızca tarayıcı `storage.local` alanında. |

## Ağ trafiği

| Hedef | Neden | Zorunlu mu? |
|---|---|---|
| `https://gemini.google.com/*` | Prompt'u yazıp göndermek | ✅ Evet |
| `https://fonts.googleapis.com`, `https://fonts.gstatic.com` | Doto / Space Grotesk / Space Mono | ❌ Hayır, fallback var |

## İzinler

`activeTab`, `storage`, `contextMenus`, `scripting`, `webNavigation`, `system.display`, `offscreen` zorunlu. `clipboardWrite` ve `<all_urls>` host izni isteğe bağlı. Statik `<all_urls>` content script yoktur.

Sayfa script'i yalnızca eklenti simgesine tıklayınca veya sağ tık menüsünden tetiklenir.

Kaynak: [README — Gizlilik ve güvenlik](https://github.com/taroxzen/T-Ozet#-gizlilik-ve-güvenlik)
