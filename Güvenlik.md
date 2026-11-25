# 🔐 Güvenlik

## Desteklenen sürümler

| Sürüm | Destek |
|---|---|
| 1.1.0 | ✅ Evet |
| 1.0.x | ❌ Hayır — 1.1.0'a yükselt |

## Güvenlik açığı bildirme

**Kamuya açık issue açma.** Özel bildirim kullan:

- [Özel güvenlik açığı bildir](https://github.com/taroxzen/T-Ozet/security/advisories/new)
- Veya [SECURITY.md](https://github.com/taroxzen/T-Ozet/blob/main/SECURITY.md) talimatlarını izle.

Bildirimde şunları ekle:

1. Etkilenen sürüm ve tarayıcı.
2. Adım adım yeniden üretme.
3. Olası etki (veri sızıntısı, izin aşımı, enjeksiyon vb.).
4. Varsa düzeltme önerisi.

## Yanıt süresi

| Aşama | Süre |
|---|---|
| İlk yanıt | 72 saat içinde |
| Doğrulama | 7 gün içinde |
| Düzeltme sürümü | Ciddiyete göre, genelde 30 gün içinde |

## Kapsam

- Eklenti kaynak kodu (`Chrome-Unpacked/`, `content/`, `background/`, `options/`, `popup/`).
- İzin kullanımı, veri akışı, prompt üretimi, depolama.
- Paketleme ve sürüm asset'leri.

Kapsam dışı: Gemini servisinin kendisi, Google hesabı güvenliği, tarayıcı güvenlik açıkları.

## Açık GitHub güvenlik özellikleri

- ✅ Private vulnerability reporting
- ✅ Dependabot alerts ve security updates
- ✅ Secret scanning + push protection
- ✅ CodeQL code scanning (`.github/workflows/codeql.yml`)
- ✅ Güvenlik politikası (`SECURITY.md`)

İlgili: [[Gizlilik]], [[SSS]]
