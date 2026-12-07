# Bakım Turu #21 — 2026-12-07

Kalıcı oturuma bağlı Routine, cron ile zamanında ateşlendi; `docs/MAINTENANCE.md`
prosedürü uygulandı.

Tur sayısı: 21 (4'e ve 12'ye bölünmüyor → periyodik görev yok).

## Taranan kaynaklar (§1 / §1b)

AGP, Compose/Navigation/CameraX, Kotlin/Hilt/coroutines/Retrofit/KSP, Play
Console politikası, Xcode/Swift/App Store Connect — 6 WebSearch sorgusu;
`android/skills` commit geçmişi WebFetch ile doğrulandı; AGP resmi sürüm
notları sayfası (`agp-9-5-0-release-notes`) WebFetch ile incelendi.

## §2a — Version catalog tam geçişi

| Giriş | Mevcut | Sonuç |
|---|---|---|
| `agp` | **9.5.1 → 9.5.3** | **Güncellendi** — 9.5.2 iki gerçek hatayı düzeltiyor (bkz. aşağı), 9.5.3'te ek public issue yok |
| `kotlin` | 2.4.21 | Güncel, değişiklik yok |
| `ksp` | 2.3.14 | Güncel, değişiklik yok |
| `composeBom` | 2026.11.01 | Güncel, değişiklik yok |
| `hilt` | 2.60.1 | Güncel, değişiklik yok |
| `coroutines` | 1.11.0 | Güncel, değişiklik yok |
| `retrofit` | 3.0.0 | Güncel, değişiklik yok |

## Bulgular ve değişiklikler

| Bulgu | Kaynak | Aksiyon |
|---|---|---|
| **AGP 9.5.2** fat AAR'larda çok katmanlı jar'ların Java resource merge hatasını (issue 581925548) ve Isolated Projects altında `implementation(project(...))` kullanımının yakında başarısız olacağı uyarısını (issue 582417470) düzeltiyor; **9.5.3**'te ek bir public issue listelenmiyor | developer.android.com/build/releases/agp-9-5-0-release-notes (WebFetch, resmi "Fixed issues" bölümü) | `android-gradle-build/SKILL.md`: `agp` 9.5.1 → 9.5.3, not eklendi |
| **AGP 9.6** henüz resmi sürüm notlarında görünmüyor (sadece 9.5.x patch'leri listeleniyor); daha önce bir kaynakta "AGP 9.6 varsayılan KGP'yi 2.4.20'ye çıkaracak ve KSP'yi otomatik yükseltmeyecek" iddiası geçti ama resmi sayfada doğrulanamadı | developer.android.com (WebFetch) | Doğrulanamadı, aksiyon alınmadı — izlemeye değer, gelecek turlarda tekrar kontrol edilecek |
| `android/skills`: 4 Aralık'ta küçük bir senkronizasyon (#299), örtüşen bir değişiklik yok | github.com/android/skills (WebFetch) | Sağlıklı |
| Navigation 3 1.2.2 stable (2 Aralık), 1.3.0-alpha06 önizleme | AndroidX sürüm sayfaları | Hiçbir skill Navigation sürümü pinlemiyor — aksiyon gerekmedi |
| Play Console: Aralık 2026'ya özel yeni bir duyuru bulunamadı; bilinen tarihler (27 Ocak 2027 contacts/location + subscription disclosure, 14 Nisan 2027 AppFunctions) değişmedi | Play Policy sayfaları | Aksiyon gerekmedi |
| Xcode/Swift: Aralık 2026'ya özel resmi bir not bulunamadı | developer.apple.com | Aksiyon gerekmedi |

## Doğrulama (§3)

```
./scripts/validate.sh   → 31 skill, 0 hata, 0 uyarı
./scripts/check-links.sh → 73 link, 0 kırık
```

## Sonuç

1 doğrulanmış, kaynak linkli sürüm güncellemesi (AGP 9.5.3).
`docs/maintenance-log.md`'ye ayrı commit ile işlenecek.
