# Bakım Turu #22 — 2026-12-14

Kalıcı oturuma bağlı Routine, cron ile zamanında ateşlendi; `docs/MAINTENANCE.md`
prosedürü uygulandı.

Tur sayısı: 22 (4'e ve 12'ye bölünmüyor → periyodik görev yok).

Not: GitHub MCP sunucusu bu organizasyon için emekliye ayrıldı; PR teslimatı
bu turdan itibaren `gh api` (REST) ile yapıldı; `subscribe_pr_activity`/
`unsubscribe_pr_activity` değişmeden kullanılmaya devam ediyor.

Ayrıca bu turun başında, geçen hafta PR #22'nin (Tur #21) check-suite
tamamlanma bildirimi hiç ulaşmadığı fark edildi (kayıp webhook teslimatı).
CI'ın zaten yeşil olduğu `gh api` ile doğrulanıp PR elle merge edildi,
`docs/maintenance-log.md`'ye Tur #21 satırı eklendi — bu rapor sadece Tur #22'yi kapsar.

## Taranan kaynaklar (§1 / §1b)

AGP, Compose/Navigation/CameraX, Kotlin/Hilt/coroutines/Retrofit/KSP, Play
Console politikası, Xcode/Swift/App Store Connect — 6 WebSearch sorgusu;
`android/skills` commit geçmişi WebFetch ile doğrulandı; Kotlin, KSP, Dagger/Hilt,
Compose resmi sürüm sayfaları WebFetch ile çapraz doğrulandı.

## §2a — Version catalog tam geçişi

| Giriş | Mevcut | Sonuç |
|---|---|---|
| `agp` | 9.5.3 | Güncel, değişiklik yok |
| `kotlin` | 2.4.21 (2.5.0 bilinçli ertelendi) | **Ertelendi** — bkz. aşağı |
| `ksp` | **2.3.14 → 2.3.15** | **Güncellendi** — minimum Gradle/KGP zorunluluğu, davranış değişikliği yok |
| `composeBom` | **2026.11.01 → 2026.12.00** | **Güncellendi** — Compose 1.13.1 bugfix |
| `hilt` | **2.60.1 → 2.61** | **Güncellendi** — 3 strict-by-default davranış değişikliği var, bkz. aşağı |
| `coroutines` | 1.11.0 | Güncel, değişiklik yok |
| `retrofit` | 3.0.0 | Güncel, değişiklik yok |

## Bulgular ve değişiklikler

| Bulgu | Kaynak | Aksiyon |
|---|---|---|
| **Kotlin 2.5.0** stable (2 Aralık, Kotlin/Wasm stable oldu) ama KSP en güncel sürümü (2.3.15, 3 Aralık) 2.5.0 desteğini resmen beyan etmiyor | kotlinlang.org/docs/releases.html, github.com/google/ksp/releases (WebFetch) | **Bilinçli olarak ertelendi** — §0 "doğrulayamadığını değiştirme" ilkesi. `android-gradle-build/SKILL.md`'ye not eklendi: KSP 2.5.0 desteğini beyan edince yükselt |
| **KSP 2.3.15**: minimum Gradle (8.13+) ve Kotlin Gradle Plugin (2.2.10+) sürüm zorunluluğu getiriyor — zaten üstündeyiz | github.com/google/ksp/releases (WebFetch) | `ksp` 2.3.14 → 2.3.15 |
| **Dagger/Hilt 2.61** (2 Aralık): map multibinding'de duplicate key tespiti, `@AssistedInject` validasyonu ve private Kotlin sınıf kontrolü artık **varsayılan olarak strict** — önceden sessizce geçen hatalar build-time'da patlayabilir (opt-out flag'leri var) | github.com/google/dagger/releases (WebFetch) | `hilt` 2.60.1 → 2.61, davranış değişikliği notu eklendi |
| **Compose BOM 2026.12.00** → Compose 1.13.1 (recomposition tracing race condition düzeltmesi) | developer.android.com/jetpack/androidx/releases/compose + compose-runtime (WebFetch) | `composeBom` 2026.11.01 → 2026.12.00 |
| `android/skills`: 4 ve 8 Aralık'ta küçük senkronizasyonlar (#299, #306), örtüşen değişiklik yok | github.com/android/skills (WebFetch) | Sağlıklı |
| Navigation 3 1.3.0-alpha06 önizleme (2 Aralık); Play Console'da Japonya ödeme yetkilendirmesi son tarihi (1 Aralık) geçti, bilgi amaçlı | AndroidX / Play Console sayfaları | Hiçbir skill etkilenmiyor — aksiyon gerekmedi |

## Doğrulama (§3)

```
./scripts/validate.sh   → 31 skill, 0 hata, 0 uyarı
./scripts/check-links.sh → 73 link, 0 kırık
```

## Sonuç

3 doğrulanmış, kaynak linkli sürüm güncellemesi (KSP 2.3.15, Hilt 2.61,
Compose BOM 2026.12.00) + 1 bilinçli erteleme (Kotlin 2.5.0, KSP desteği
bekleniyor). `docs/maintenance-log.md`'ye ayrı commit ile işlenecek.
