# Bakım Turu #23 — 2026-12-21

Kalıcı oturuma bağlı Routine, cron ile zamanında ateşlendi; `docs/MAINTENANCE.md`
prosedürü uygulandı.

Tur sayısı: 23 (4'e ve 12'ye bölünmüyor → periyodik görev yok).

## Taranan kaynaklar (§1 / §1b)

AGP, Compose/Navigation/CameraX, Kotlin/Hilt/coroutines/Retrofit/KSP, Play
Console politikası, Xcode/Swift/App Store Connect — 6 WebSearch sorgusu;
`android/skills` commit geçmişi + KSP resmi sürüm notları WebFetch ile
doğrulandı.

## §2a — Version catalog tam geçişi

| Giriş | Mevcut | Sonuç |
|---|---|---|
| `agp` | 9.5.3 | Güncel, değişiklik yok |
| `kotlin` | 2.4.21 (2.5.0 ertelemesi devam ediyor) | **Erteleme sürüyor** — KSP 2.3.16 itibarıyla hâlâ 2.5.0 desteği beyan edilmiyor |
| `ksp` | **2.3.15 → 2.3.16** | **Güncellendi** — processor classloader caching + incremental build düzeltmeleri |
| `composeBom` | 2026.12.00 | Güncel, değişiklik yok |
| `hilt` | 2.61 | Güncel, değişiklik yok |
| `coroutines` | 1.11.0 | Güncel, değişiklik yok |
| `retrofit` | 3.0.0 | Güncel, değişiklik yok |

## Bulgular ve değişiklikler

| Bulgu | Kaynak | Aksiyon |
|---|---|---|
| **KSP 2.3.16** (16 Aralık): processor classloader caching, incremental build düzeltmeleri, `Origin.JAVA_LIB`, supertype memoization — davranış değişikliği yok, Kotlin 2.5.0 desteği hâlâ beyan edilmiyor | github.com/google/ksp/releases (WebFetch) | `ksp` 2.3.15 → 2.3.16 |
| Kotlin 2.5.0 ertelemesi 2. haftaya girdi — KSP hâlâ resmen desteklemiyor | github.com/google/ksp/releases (WebFetch) | Erteleme sürüyor, her turda tekrar kontrol edilecek |
| `android/skills`: 8, 14, 17 Aralık'ta sadece bot senkronizasyonları (#306, #313, #318), insan tarafından yazılmış son commit hâlâ 21 Ekim'den (#247) — örtüşen değişiklik yok | github.com/android/skills (WebFetch) | Sağlıklı |
| Play Console: Aralık ayına özel yeni bir duyuru yok; Japonya ödeme yetkilendirme son tarihi (1 Aralık) ve bilinen 27 Ocak 2027 tarihleri değişmedi | Play Policy sayfaları | Aksiyon gerekmedi |
| Xcode/Swift: Aralık ayına özel resmi bir not bulunamadı | developer.apple.com | Aksiyon gerekmedi |

## last_reviewed güncellemesi

`android-gradle-build/SKILL.md`: 2026-11 → 2026-12 (bu ay art arda birkaç turda
dokunuldu, damga güncel aya çekildi).

## Doğrulama (§3)

```
./scripts/validate.sh   → 31 skill, 0 hata, 0 uyarı
./scripts/check-links.sh → 73 link, 0 kırık
```

## Sonuç

1 doğrulanmış, kaynak linkli sürüm güncellemesi (KSP 2.3.16); Kotlin 2.5.0
ertelemesi sürüyor. `docs/maintenance-log.md`'ye ayrı commit ile işlenecek.
